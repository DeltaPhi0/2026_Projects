<img src="../assets/header-backup.svg" alt="02 Automated Cloud Backup" width="100%" />

<br/>

[← Back to Index](../README.md) · [Remote Boot](../remoteBoot/README.md) · **Cloud Backup** · [Docker Stack](../docker/README.md) · [Rust Website](../website/README.md)

---

## Overview

A home server needs working backups before a drive fails or a config change breaks something important. To protect both my containers and my host setup, I wrote two daily backup scripts.

Both scripts run on a daily cron schedule and upload compressed archives to an offsite cloud remote (Google Drive via `rclone`).

## Two Separate Backup Jobs

Instead of cramming everything into one giant archive, I split Docker data from host OS files. If one job hits an error, the other still finishes and uploads cleanly.

1. **Docker State (`dockerBackup.sh`)**: Archives persistent container directories and volumes while leaving `--exclude` rules ready for active sockets, caches, and temporary downloads.
2. **Host OS State (`systemServerBackup.sh`)**: Archives the key host directories (`/home`, `/usr`, `/var`, `/snap`, `/opt`, `/boot`, `/etc`). By naming those folders directly instead of `/`, virtual filesystems such as `/proc` and `/sys` are left out, and `--exclude` filters out anything unwanted.

## Exit Codes, Transport, and Disk Cleanup

* **Exit code handling**: `tar` returns exit code `1` whenever a log file changes while being read. The scripts treat both `0` (clean success) and `1` (file changed warnings) as safe to upload, while stopping immediately on exit code `2` or any fatal error.
* **Encrypted transfer**: Uploads run through `rclone`. Credentials live in the user's local `rclone` config instead of being written inside the scripts.
* **Local cleanup**: Once `rclone move` finishes without errors, the local `.tar.gz` staging file is removed so the server SSD does not fill up.

---

## Scripts

### 1. `dockerBackup.sh`

```bash
#!/bin/bash
# dockerBackup.sh: archives persistent Docker files and syncs offsite

# CONFIG
SOURCE_DIR="docker"
PARENT_DIR="/home/user"
DEST_LOCAL="/home/user/backup/dockerBackup"
FILENAME="dockerBackup_$(date +%Y-%m-%d).tar.gz"

# Rclone Config
REMOTE_NAME="gdrive"
REMOTE_DEST="$REMOTE_NAME:DockerBackups"

mkdir -p "$DEST_LOCAL"

# THE BACKUP
tar -czf "$DEST_LOCAL/$FILENAME" \
  --warning=no-file-changed \
  --exclude="" \
  -C "$PARENT_DIR" "$SOURCE_DIR"
# Add multiple --exclude flags above for folders or files to skip

# Capture the exit code
EXIT_CODE=$?

# Logic: 0 = Success, 1 = Warnings (like 'socket ignored' or 'file changed')
if [ $EXIT_CODE -eq 0 ] || [ $EXIT_CODE -eq 1 ]; then
    sudo -u user rclone move "$DEST_LOCAL/$FILENAME" "$REMOTE_DEST/" --progress

    if [ $? -eq 0 ]; then
        echo "Upload complete. Cleaning up"
        sudo -u user rclone delete "$REMOTE_DEST/"
        sudo rm "$DEST_LOCAL/dockerBackup_*"
    else
        echo "rclone upload failed"
        exit 1
    fi
else
    echo "Tar failed with exit code $EXIT_CODE."
    exit 1
fi
```

---

### 2. `systemServerBackup.sh`

```bash
#!/bin/bash
# systemServerBackup.sh: archives OS config state and syncs offsite

# CONFIG
DEST_LOCAL="/home/user/backup/fullSystemServer"
FILENAME="fullServerBackup_$(date +%Y-%m-%d).tar.gz"

# Rclone Config
REMOTE_NAME="gdrive"
REMOTE_DEST="$REMOTE_NAME:serverBackups"

mkdir -p "$DEST_LOCAL"

# THE BACKUP
tar -czf "$DEST_LOCAL/$FILENAME" \
  --warning=no-file-changed \
  --exclude="" \
  /home /usr /var /snap /opt /boot /etc
# Add multiple --exclude flags above for folders or files to skip

# Capture the exit code
EXIT_CODE=$?

# Logic: 0 = Success, 1 = Warnings (like 'socket ignored' or 'file changed')
if [ $EXIT_CODE -eq 0 ] || [ $EXIT_CODE -eq 1 ]; then
    sudo -u user rclone move "$DEST_LOCAL/$FILENAME" "$REMOTE_DEST/" --progress

    if [ $? -eq 0 ]; then
        echo "Upload complete. Cleaning up"
        sudo -u user rclone delete "$REMOTE_DEST/"
        sudo rm "$DEST_LOCAL/fullServerBackup_*"
    else
        echo "rclone upload failed"
        exit 1
    fi
else
    echo "Tar failed with exit code $EXIT_CODE."
    exit 1
fi
```
