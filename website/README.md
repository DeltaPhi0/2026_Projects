<img src="../assets/header-website.svg" alt="04 Self Hosted Rust Website" width="100%" />

<br/>

[← Back to Index](../README.md) · [Remote Boot](../remoteBoot/README.md) · [Cloud Backup](../automatedBackup/README.md) · [Docker Stack](../docker/README.md) · **Rust Website**

---

## Overview

Instead of paying for cloud hosting, I run my personal website on my home server (**Phi**) inside isolated Docker networks.

The goal was a fast personal site at **zero monthly hosting cost**. Using Cloudflare Tunnels and separate bridge networks, the site is reachable from the public internet without opening a single port on my home router.

## Network Isolation

Even when services live on the same machine, they are split across separate Docker bridge networks so the tunnel container cannot talk directly to the web application.

### Traffic Path

1. **Public DNS and Proxy**: Requests arrive at the `eu.org` domain through Cloudflare.
2. **Tunnel Container**: `cloudflared` maintains an outbound tunnel from **Network A** (`tunnel-net`).
3. **Reverse Proxy Bridge**: **Nginx Proxy Manager (NPM)** is the only container attached to both **Network A** and **Network B** (`tunnel-net2`).
4. **Application Container**: The `crimson` **Rust (`Axum`)** server and static files sit on **Network B** with no direct route to the tunnel or the open internet.

```mermaid
graph LR
    subgraph Internet
        User[Visitor] --> CF[Cloudflare Proxy]
    end

    subgraph Phi_Host [Home Server: Phi]
        direction TB
        subgraph Net_A [Docker Network: Tunnel]
            Tunnel[cloudflared]
        end

        subgraph Net_B [Docker Network: Web]
            Web[Static Files]
            App[Rust Axum Backend]
        end

        Proxy[Nginx Proxy Manager]
    end

    CF -->|Encrypted Tunnel| Tunnel
    Tunnel --- Proxy
    Proxy --- Web
    Proxy --- App
```

---

## Implementation Details

### 1. Network Segmentation

In `docker-compose.yml`, `cloudflared` and `crimson` sit on separate external networks (`tunnel-net` and `tunnel-net2`).

* **No direct path**: `cloudflared` cannot reach the Rust container directly.
* **Single bridge**: All requests pass through **Nginx Proxy Manager**, keeping routing and TLS handling in one place.

### 2. Rust Backend (`crimson`)

The backend in [`src/`](./src) uses `Axum`, `SQLx`, and SQLite:

* **Rate and size limits**: `tower-governor` restricts contact form submissions to `1` request every `60` seconds per IP (with a burst of `2`) and CLI requests to `1` per second, while `RequestBodyLimitLayer` caps request bodies at `2 MB` to block spam and DoS floods.
* **Input validation**: Form fields are validated with the `validator` crate and checked for blank values before writing to SQLite.
* **Response headers**: `routes.rs` explicitly sets `Content-Security-Policy`, `X-Frame-Options` (`DENY`), and `X-Content-Type-Options` (`nosniff`) to block XSS and clickjacking.

### 3. Container Setup

* **Two stage build**: [`Dockerfile`](./Dockerfile) compiles the release binary in `rust:latest` and copies only the compiled `crimson-engine` binary and `public` folder into `debian:bookworm-slim`.
* **Unprivileged user**: The container creates `appuser` (`--disabled-login --no-create-home --system`) and switches to `USER appuser` before running the binary.

### 4. Host Firewall and Domain

* **Zero open router ports**: Because `cloudflared` connects outward, the home router exposes zero inbound ports and hides my residential IP from scanners.
* **Host firewall**: **UFW** restricts host traffic while Docker containers communicate internally over bridge networks.
* **Domain and TLS**: Uses a free `eu.org` domain with Let's Encrypt TLS certificates.

---

## Stack Summary

| Component | Choice | Purpose |
| :--- | :--- | :--- |
| **Backend** | Rust (`Axum`, `SQLx`) | Memory safe API, CLI endpoint, and static file server. |
| **Domain** | `eu.org` | Free community domain registration. |
| **Tunnel** | `cloudflared` | Outbound tunnel without router port forwarding. |
| **Proxy** | Nginx Proxy Manager | Internal bridge routing and Let's Encrypt TLS. |
| **Database** | SQLite | Lightweight storage for contact form messages. |
| **Firewall** | UFW and Cloudflare | Host filtering and public proxy protection. |
