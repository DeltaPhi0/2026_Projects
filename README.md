<div align="center">

<img src="./assets/banner.svg" alt="2026 Projects homelab banner" width="100%" />

<br/>

**[Remote Boot](./remoteBoot)** · **[Cloud Backup](./automatedBackup)** · **[Docker Stack](./docker)** · **[Rust Website](./website)** · **[me.bydelta.dev](https://me.bydelta.dev)** · **[Profile](https://github.com/DeltaPhi0)**

</div>

<img src="./assets/divider.svg" alt="" width="100%" />

### Overview

> This repository is where I document how I set up my hardware, what I want to build next, and why I picked each approach. Sometimes I break my own server, fix it, and write down the lesson.

Here you will find the setups, scripts, and configs running on **Phi**, my Linux home server. Everything focuses on practical Linux administration, network isolation, automated backups, and hosting small services without paying for cloud VMs.

<img src="./assets/divider.svg" alt="" width="100%" />

### System Overview

<img src="./assets/architecture.svg" alt="Phi host architecture showing traffic, boot, and backup paths" width="100%" />

<img src="./assets/divider.svg" alt="" width="100%" />

### Project Index

<table>
<tr>
<td width="50%" valign="top">

#### `01` · [Remote Boot and LUKS Unlocker](./remoteBoot)

Bash scripts for powering on and unlocking an encrypted, headless Linux server. Triggers Wake on LAN from a VPN gateway and opens an interactive Dropbear initramfs SSH session to enter the LUKS passphrase during early boot.

</td>
<td width="50%" valign="top">

#### `02` · [Automated Cloud Backup](./automatedBackup)

Daily Bash scripts managed by cron that archive Docker volumes and host configuration directories into timestamped `.tar.gz` bundles, handle `tar` warning exit codes cleanly, and upload them offsite with `rclone`.

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### `03` · [Docker Infrastructure](./docker)

Breakdown of over 20 active containers split across separate Docker Compose stacks. Covers internal bridge isolation, single entry routing through Nginx Proxy Manager, container health checks, and a real Compose example.

</td>
<td width="50%" valign="top">

#### `04` · [Self Hosted Rust Website](./website)

Personal website hosted on Phi for zero monthly hosting cost using an `eu.org` domain, `cloudflared`, Nginx Proxy Manager, and a `crimson` Rust (`Axum` and SQLite) backend with zero open ports on the home router.

</td>
</tr>
</table>

<img src="./assets/divider.svg" alt="" width="100%" />

### Live Dashboard Previews

<table>
<tr>
<td width="50%" valign="top" align="center">

<a href="./screenshots/homarr.png"><img src="./screenshots/homarr.png" alt="Homarr dashboard showing system metrics and service shortcuts" width="100%" /></a>

**Homarr** · CPU, memory, active Docker containers, and local service links

</td>
<td width="50%" valign="top" align="center">

<a href="./screenshots/dozzle.png"><img src="./screenshots/dozzle.png" alt="Dozzle live container logs and resource usage" width="100%" /></a>

**Dozzle** · Live container logs and resource stats for Immich, FlareSolverr, and Homarr

</td>
</tr>
</table>

<img src="./assets/divider.svg" alt="" width="100%" />

### Core Rules

<table>
<tr>
<td width="33%" valign="top">

#### Security by Default

Remove default passwords, require SSH key login, encrypt disks at rest with LUKS, and keep database ports off the host network.

</td>
<td width="33%" valign="top">

#### Automate Repeats

If a task has to be done more than twice by hand, turn it into a small script that logs what happened and fails loudly on errors.

</td>
<td width="33%" valign="top">

#### Write Things Down

Record config choices and network paths clearly so future me, or anyone reading these folders, can see why each piece exists.

</td>
</tr>
</table>

<img src="./assets/divider.svg" alt="" width="100%" />

<div align="center">

Questions, feedback, or security tips? Reach out through my **[GitHub profile](https://github.com/DeltaPhi0)** or **[me.bydelta.dev](https://me.bydelta.dev)**.

<br/>

<img src="./assets/footer.svg" alt="2026_projects hosted on Phi" width="100%" />

</div>
