<img src="../assets/header-remote-boot.svg" alt="01 Remote Boot and LUKS Unlocker" width="100%" />

<br/>

[← Back to Index](../README.md) · **Remote Boot** · [Cloud Backup](../automatedBackup/README.md) · [Docker Stack](../docker/README.md) · [Rust Website](../website/README.md)

---

## Overview

This folder documents the scripts I wrote to power on and unlock my headless, full disk encrypted (LUKS) home server remotely.

Instead of leaving a former gaming PC running all day and night, I keep the server turned off and encrypted on disk. Whenever I need it, I run one command from my laptop or phone that wakes the machine, waits for the early boot SSH daemon, and forwards the LUKS passphrase prompt straight to my terminal.

From power on to running containers, the full sequence takes around one minute.

## How the Double TTY Tunnel Works

The workflow is split into small Bash scripts stored on a lightweight, always on VPN gateway (`VPNServ`).

```mermaid
sequenceDiagram
    participant Admin as Client Device
    participant Gateway as VPN Gateway (VPNServ)
    participant Server as Main Server (Dropbear)

    Admin->>Gateway: ssh -t (Run totalControl.sh)
    Note over Gateway: totalControl.sh triggers magik.sh
    Gateway->>Server: Broadcast magic packet (Wake on LAN)
    Note over Gateway: Ping loop waits for host reply
    Server-->>Gateway: ICMP echo reply received
    Note over Gateway: totalControl.sh triggers unlockPhi.sh
    Gateway->>Server: ssh -tt (Double TTY tunnel)
    Admin->>Server: cryptroot-unlock prompt forwarded to Client
```

---

## Scripts

### 1. `connectGateway.sh`

Run this from a laptop or phone to connect to the VPN gateway and start the boot sequence.

```bash
#!/bin/bash
# Connects to the VPN gateway and starts totalControl.sh
# Usage: run from your local machine

ssh -t user@VPNServ "/home/user/code/bin/totalControl.sh"
```

### 2. `totalControl.sh`

Stored on the VPN gateway. Sends the magic packet, polls until the server responds on the LAN, and calls the unlock script.

```bash
#!/bin/bash
# totalControl.sh: runs wake and unlock scripts in sequence

~/code/bin/magik.sh
echo "Waiting for Dropbear to wake up..."

# Wait for the IP to respond to ping before trying SSH
while ! ping -c 1 -n -w 1 192.168.202.X > /dev/null 2> /dev/null; do
    printf "."
    sleep 1
done

echo -e "\nSystem is up! Sending unlock command..."
~/code/bin/unlockPhi.sh
```

### 3. `magik.sh`

Stored on the VPN gateway. Sends the Wake on LAN magic packet to the server network card.

```bash
#!/bin/bash
# magik.sh: broadcasts the Wake on LAN packet

# Replace with the MAC address of the target server
wakeonlan XX:XX:XX:XX:XX:XX
```

### 4. `unlockPhi.sh`

Stored on the VPN gateway. Uses `ssh -tt` so the interactive password prompt passes back through the gateway to your local screen.

```bash
#!/bin/bash
# unlockPhi.sh: Double TTY unlock tunnel

REMOTE_IP="192.168.202.X"
KEY_PATH="$HOME/.ssh/VPNServ_key"

# The -tt flag forces an interactive TTY back to the client terminal.
# StrictHostKeyChecking is disabled here because the Dropbear initramfs
# environment uses a different host key than the booted OS.

ssh -tt -i "$KEY_PATH" \
    -o "UserKnownHostsFile=/dev/null" \
    -o "StrictHostKeyChecking=no" \
    root@$REMOTE_IP "cryptroot-unlock"
```

> **Note**: Splitting tasks into tiny scripts is a habit from breaking big problems into small pieces. In Bash, keeping single purpose scripts also makes it easier to swap out or reuse parts when needed.
