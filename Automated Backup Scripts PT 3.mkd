# Raspberry Pi Homelab: Automated Weekly Backups with Bash and systemd

## Overview

This guide documents how to configure automated weekly backups for a Raspberry Pi homelab running Docker containers.

The backup system uses a Bash script to back up application data and configurations, while `systemd` manages execution and scheduling.

### Applications backed up

- **Home Assistant:** SQLite database, configuration files, and Docker Compose configuration.
- **Pi-hole:** Teleporter backup archive and Docker Compose configuration.
- **Homarr:** Application data, Docker Compose configuration, and environment file.

### Backup destination

The backups are stored on an external USB drive mounted at:

```bash
/mnt/pi_storage/backups
```

The backup script creates dated directories so that each backup run is kept separately.

---

# 1. System Requirements

This configuration was tested on:

- Raspberry Pi
- Debian GNU/Linux 13 (Trixie)
- systemd 257
- Docker Engine
- Docker containers: `homeassistant`, `pihole`, and `homarr`
- External USB storage formatted as ext4

The external drive must be mounted before backups can run.

## Verify the external drive

Check mounted filesystems:

```bash
lsblk -f
```

Check the mount point:

```bash
findmnt /mnt/pi_storage
```

Verify that the directory is actually a mounted filesystem:

```bash
mountpoint /mnt/pi_storage
```

**Important:** The backup script checks that the external drive is mounted and verifies its UUID before writing backups. This helps prevent backups from accidentally being written to the Raspberry Pi's internal storage.

---

# 2. Create the Backup Script

Create the script:

```bash
sudo nano /usr/local/sbin/homelab-backup.sh
```

Set the script permissions:

```bash
sudo chmod 750 /usr/local/sbin/homelab-backup.sh
```

The script performs the following tasks:

1. Checks that the external backup drive is mounted.
2. Verifies the drive UUID.
3. Creates a dated backup directory.
4. Backs up Home Assistant.
5. Exports and verifies the Pi-hole Teleporter archive.
6. Stops Homarr temporarily and backs up its application data.
7. Checks the Homarr SQLite database.
8. Restarts Homarr.
9. Reports whether the backup completed successfully.

## Home Assistant backup

The Home Assistant backup includes:

- SQLite database backup using SQLite's `.backup` command.
- Configuration files archived using `tar`.
- Docker Compose configuration.

The live database, WAL, SHM, lock, and log files are excluded from the configuration archive because the database is backed up separately.

## Pi-hole backup

Pi-hole uses its built-in Teleporter functionality.

The script runs:

```bash
docker exec -w /tmp pihole pihole-FTL --teleporter
```

The resulting ZIP archive is copied from the container to the backup directory.

The script then:

- Sets restrictive file permissions.
- Checks ZIP archive integrity.
- Saves the Pi-hole Docker Compose configuration.

## Homarr backup

Homarr is stopped temporarily to help ensure application data is copied consistently.

Its backup includes:

- Application data.
- Docker Compose configuration.
- `.env` environment file.

The script also secures file permissions and checks the SQLite database using:

```sql
PRAGMA integrity_check;
```

Homarr is restarted after the backup process.

## Error handling and completion reporting

The script uses an EXIT trap to run a final handler regardless of whether the backup succeeds or fails.

The handler:

- Saves the original exit status.
- Restarts Homarr if the script stopped it.
- Treats a failed Homarr restart as a backup failure.
- Prints a final success or failure message.
- Returns the appropriate exit status to systemd.

The successful completion message looks like:

```text
========================================
       HOMELAB BACKUP FINISHED
========================================

Homarr restarted successfully.

BACKUP COMPLETED SUCCESSFULLY
Backup date: YYYY-MM-DD
Backup location: /mnt/pi_storage/backups
========================================
```

---

# 3. Test the Backup Script Manually

Before configuring automatic scheduling, test the script manually:

```bash
sudo /usr/local/sbin/homelab-backup.sh
```

Check the backup directory:

```bash
sudo ls -lah /mnt/pi_storage/backups
```

Check that the dated backup folders contain the expected application backups.

**Do not proceed until the manual backup completes successfully.**

---

# 4. Create a systemd Service

The service allows systemd to execute the backup script and track its success or failure.

Create the service file:

```bash
sudo nano /etc/systemd/system/homelab-backup.service
```

Add:

```ini
[Unit]
Description=Raspberry Pi Homelab Backup
Requires=docker.service
After=docker.service

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/homelab-backup.sh
TimeoutStartSec=2h
UMask=0077
```

### Explanation

| Setting | Purpose |
|---|---|
| `Description` | Identifies the service. |
| `Requires=docker.service` | Requires Docker to be available. |
| `After=docker.service` | Starts the backup after Docker. |
| `Type=oneshot` | Runs the script once and exits. |
| `ExecStart` | Specifies the backup script. |
| `TimeoutStartSec=2h` | Allows up to two hours for the backup. |
| `UMask=0077` | Restricts permissions on newly created files. |

Save and close Nano.

---

# 5. Create the Weekly systemd Timer

Create the timer file:

```bash
sudo nano /etc/systemd/system/homelab-backup.timer
```

Add:

```ini
[Unit]
Description=Weekly Raspberry Pi Homelab Backup Timer

[Timer]
OnCalendar=Sun *-*-* 03:00:00
Persistent=true
Unit=homelab-backup.service

[Install]
WantedBy=timers.target
```

### Explanation

| Setting | Purpose |
|---|---|
| `OnCalendar` | Schedules backups every Sunday at 3:00 AM. |
| `Persistent=true` | Runs a missed scheduled backup once after the system comes back online. |
| `Unit` | Specifies which service the timer activates. |
| `WantedBy=timers.target` | Allows the timer to be enabled at boot. |

The schedule uses the Raspberry Pi's local timezone.

Check the timezone:

```bash
timedatectl
```

---

# 6. Reload systemd

After creating or modifying the service and timer files, reload systemd:

```bash
sudo systemctl daemon-reload
```

This makes systemd recognize the new configuration files.

---

# 7. Verify the Configuration

Check the service file:

```bash
systemctl --no-pager cat homelab-backup.service
```

Check the timer file:

```bash
systemctl --no-pager cat homelab-backup.timer
```

Verify the timer configuration:

```bash
sudo systemd-analyze verify /etc/systemd/system/homelab-backup.timer
```

A verification issue involving a generated mount dependency from Docker may require additional investigation. In this setup, the external drive mount was confirmed active, and the service itself was successfully tested through systemd.

---

# 8. Test the systemd Service

Run the backup through systemd rather than executing the script directly:

```bash
sudo systemctl start homelab-backup.service
```

Check its status:

```bash
systemctl --no-pager status homelab-backup.service
```

For a successful `Type=oneshot` service, the status may show:

```text
Active: inactive (dead)
```

This is normal. It means the one-time task completed and no process remains running.

Look for:

```text
BACKUP COMPLETED SUCCESSFULLY
Finished homelab-backup.service
```

Review the logs:

```bash
sudo journalctl -u homelab-backup.service -n 50 --no-pager
```

This confirms that systemd received the script's completion status and recorded the output.

---

# 9. Enable the Weekly Timer

Once the service has been tested successfully, enable and start the timer:

```bash
sudo systemctl enable --now homelab-backup.timer
```

This command:

- Enables the timer to start automatically at boot.
- Starts the timer immediately.
- Does not execute a backup immediately.

Check the timer:

```bash
systemctl --no-pager status homelab-backup.timer
```

A correctly running timer should show:

```text
Loaded: loaded (...; enabled; ...)
Active: active (waiting)
Trigger: Sun ...
```

Check the next scheduled execution:

```bash
systemctl list-timers homelab-backup.timer
```

The output should show the next scheduled backup.

---

# 10. Monitoring and Maintenance

## Check the next scheduled backup

```bash
systemctl list-timers homelab-backup.timer
```

## Review the latest backup logs

```bash
sudo journalctl -u homelab-backup.service -n 50 --no-pager
```

## Review the last seven days of logs

```bash
sudo journalctl -u homelab-backup.service --since "7 days ago" --no-pager
```

## Manually trigger a backup

If you want to run a backup outside the normal schedule:

```bash
sudo systemctl start homelab-backup.service
```

## Stop and disable automatic backups

```bash
sudo systemctl disable --now homelab-backup.timer
```

---

# 11. Final Configuration

The completed setup uses two systemd files:

```text
/etc/systemd/system/
├── homelab-backup.service
└── homelab-backup.timer
```

The backup script is located at:

```text
/usr/local/sbin/homelab-backup.sh
```

The backups are stored at:

```text
/mnt/pi_storage/backups/
```

### Final verification results

The following were successfully tested:

- Manual backup script execution.
- Home Assistant database backup.
- Home Assistant configuration backup.
- Pi-hole Teleporter export.
- Pi-hole ZIP integrity verification.
- Homarr application data backup.
- Homarr SQLite integrity check.
- Homarr restart after backup.
- systemd service execution.
- Successful completion reporting.
- Weekly systemd timer activation.

The timer was enabled successfully and showed:

```text
Loaded: loaded (...; enabled; ...)
Active: active (waiting)
```

The first scheduled execution was:

```text
Sunday, December 6, 2026
03:00 AM PST
```

---

# 12. Future Improvements

The current setup provides automated backups on the external USB drive. However, the backups and live application data are still stored on the same physical drive.

For better disaster recovery, consider adding:

1. **Backup retention:** Automatically delete old backup directories after a defined retention period.
2. **Off-device backups:** Copy backups to another physical device or remote storage.
3. **Encryption:** Encrypt backups before transferring them off-device.
4. **Restore testing:** Periodically test restoring Home Assistant, Pi-hole, and Homarr from their backups.

A backup is only truly useful if it can be restored successfully.

---

## Conclusion

This project provides a simple automated backup system for a Raspberry Pi Docker homelab using Bash and systemd.

The backup script handles application-specific backup procedures, while systemd provides reliable scheduling, startup integration, logging, and service management.

**The weekly backup timer is enabled, and the systemd backup service has completed a successful test run.**
