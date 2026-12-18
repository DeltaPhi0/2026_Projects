<img src="../assets/header-docker.svg" alt="03 Docker Infrastructure" width="100%" />

<br/>

[← Back to Index](../README.md) · [Remote Boot](../remoteBoot/README.md) · [Cloud Backup](../automatedBackup/README.md) · **Docker Stack** · [Rust Website](../website/README.md)

---

## Overview

Every service on my home server runs inside Docker. Instead of bundling unrelated apps into one large Compose file, I keep over 20 separate Docker Compose stacks so breaking or updating one service leaves the rest untouched.

This page covers how the containers are grouped, how Docker bridge networks keep databases isolated, and a full Compose configuration from the server.

## Network Isolation and Routing

Backend databases never bind ports on the host machine and never join the public proxy network. External requests enter through a single reverse proxy (Nginx Proxy Manager) with TLS enabled.

## Services Running on Phi

| Category | Services Deployed | Purpose |
| :--- | :--- | :--- |
| **DNS and Routing** | Nginx Proxy Manager, Pihole | Local DNS resolution, ad blocking, and TLS reverse proxying. |
| **Monitoring and Updates** | Watchtower, Uptime Kuma, Dozzle, Dashdot, Deunhealth | Automatic container updates, uptime alerts, health restarts, and live log viewing. |
| **Data and Notes** | Immich, Trilium, Anki Sync, Nextcloud, Vaultwarden | Photo backups with search, personal notes, flashcard sync, file storage, and password vault. |
| **Media and Learning** | The Arr Stack, Jellyseerr, Navidrome, Kavita, Audiobookshelf, Moodle | Media automation, music, ebooks, audiobooks, and self hosted courses. |
| **Development** | Code Server | Browser based VS Code editor for remote edits on the server. |

## Compose Example: `4gaBoards`

Below is the configuration I use for running `4gaBoards`, a project board I use daily and recommend trying.

**Key choices:**

1. **Private database network**: The `db` container sits only on `boards-network` with zero host port mappings, so nothing outside the stack can reach PostgreSQL.
2. **Proxy only access**: The app container binds no host ports. Traffic reaches it only through the external `proxy-net` bridge managed by Nginx Proxy Manager (`TRUST_PROXY: "true"`).
3. **Pinned database updates**: A Watchtower label blocks automatic major image updates on `db` to avoid surprise schema changes or database corruption.
4. **Startup health check**: The app container waits until `pg_isready` passes before starting, preventing boot crash loops after a server restart.

```yaml
services:
  db:
    image: postgres:16-alpine
    container_name: 4gaboards-db
    restart: always
    networks:
      - boards-network
    volumes:
      - db-data:/var/lib/postgresql/data
    environment:
      POSTGRES_DB: 4gaBoards
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_INITDB_ARGS: '-A scram-sha-256'
    labels:
      - "com.centurylinklabs.watchtower.enable=false"
    healthcheck:
      test: ['CMD-SHELL', 'pg_isready -U postgres -d 4gaBoards']
      interval: 5s
      timeout: 5s
      retries: 5

  4gaBoards:
    image: ghcr.io/rargames/4gaboards:latest
    container_name: 4gaboards-app
    restart: always
    networks:
      - boards-network  # Private database link
      - proxy-net       # Public proxy link to NPM
    volumes:
      - user-avatars:/home/user/Pictures/avatars
      - project-background-images:/home/user/Pictures/projBackground
      - attachments:/home/user/Pictures/attachments
    environment:
      BASE_URL: https://boards.mydomain.com
      SECRET_KEY: ${SECRET_KEY}
      DATABASE_URL: postgresql://postgres:${DB_PASSWORD}@4gaboards-db/4gaBoards
      NODE_ENV: production
      TRUST_PROXY: "true"
    depends_on:
      db:
        condition: service_healthy

volumes:
  user-avatars:
  project-background-images:
  attachments:
  db-data:

networks:
  boards-network:
  proxy-net:
    external: true
```
