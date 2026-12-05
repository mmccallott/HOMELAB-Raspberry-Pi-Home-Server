# Raspberry Pi Home Lab — Backup Preparation

**Date:** December 4, 2026  
**Status:** Initial manual backups completed and verified  
**Next milestone:** Build an automated weekly backup system using Bash and systemd

## 1. Project objective

Before making further security or infrastructure changes to the Raspberry Pi home lab, establish a reliable backup process for the existing Docker services.

The immediate goal was to create manual backups of:

- Home Assistant
- Pi-hole
- Homarr

The longer-term goal is to automate these backups with a single Bash script and a weekly systemd timer.

A key learning objective is to understand Linux administration, Bash scripting, Docker, file permissions, and systemd rather than simply copying commands without understanding them.

## 2. Storage and backup location

External USB HDD:

```text
/mnt/pi_storage
```

Backup root directory:

```text
/mnt/pi_storage/backups/
```

Backup directories:

```text
/mnt/pi_storage/backups/
├── homeassistant/
│   └── home-assistant_v2.db
├── pihole/
│   └── 2026-12-04/
│       └── pi-hole_pihole_teleporter_2026-12-04_16-17-00_PST.zip
└── homarr/
    └── 2026-12-04/
        ├── appdata/
        │   ├── db/
        │   │   └── db.sqlite
        │   ├── redis/
        │   │   └── dump.rdb
        │   └── trusted-certificates/
        ├── compose.yaml
        └── .env
```

The `lost+found` directory on the external HDD is a normal ext4 filesystem directory and was left untouched.

## 3. Home Assistant backup

### Database information

Home Assistant uses SQLite for its database.

Original database:

```text
/mnt/pi_storage/docker/homeassistant/config/home-assistant_v2.db
```

The database had associated WAL and SHM files:

- `home-assistant_v2.db`
- `home-assistant_v2.db-wal`
- `home-assistant_v2.db-shm`

Because the SQLite database was actively being used, copying only the database file directly could produce an inconsistent backup.

### SQLite installation

Installed SQLite command-line tools:

```bash
sudo apt install sqlite3
```

Verified installation:

```bash
sqlite3 --version
```

Installed version:

```text
3.46.1
```

### Database backup

Created a backup directory:

```bash
mkdir -p /mnt/pi_storage/backups/homeassistant
```

Used SQLite's built-in backup command:

```bash
sudo sqlite3 /mnt/pi_storage/docker/homeassistant/config/home-assistant_v2.db ".backup '/mnt/pi_storage/backups/homeassistant/home-assistant_v2.db'"
```

Changed ownership:

```bash
sudo chown bolab15:bolab15 /mnt/pi_storage/backups/homeassistant/home-assistant_v2.db
```

Restricted file permissions:

```bash
chmod 600 /mnt/pi_storage/backups/homeassistant/home-assistant_v2.db
```

### Verification

Ran:

```bash
sudo sqlite3 /mnt/pi_storage/backups/homeassistant/home-assistant_v2.db "PRAGMA integrity_check;"
```

Result:

```text
ok
```

**Status:** Database backup created and SQLite integrity check passed.

**Outstanding:** This backup contains only the Home Assistant database. The complete `/config` directory, Compose file, and other configuration files still need to be included in the automated backup.

## 4. Pi-hole backup

### Version information

At the time of backup:

| Component | Installed version |
|---|---|
| Pi-hole Core | v6.6 |
| Pi-hole Web | v6.6.1 |
| Pi-hole FTL | v6.9 |

### Teleporter backup

Used Pi-hole's Teleporter functionality:

```bash
docker exec -w /tmp pihole pihole-FTL --teleporter
```

The command generated:

```text
pi-hole_pihole_teleporter_2026-12-04_16-17-00_PST.zip
```

The command displayed a warning:

```text
Trying to free NULL pointer in readEnvValue() (/app/src/config/env.c:283)
```

However, it also reported the environment variables being processed and successfully generated the archive.

### Copying the archive

Created the dated backup directory:

```bash
mkdir -p /mnt/pi_storage/backups/pihole/2026-12-04
```

Copied the archive from the container to the host:

```bash
sudo docker cp pihole:/tmp/pi-hole_pihole_teleporter_2026-12-04_16-17-00_PST.zip /mnt/pi_storage/backups/pihole/2026-12-04/
```

### Verification

Tested the archive:

```bash
unzip -t /mnt/pi_storage/backups/pihole/2026-12-04/pi-hole_pihole_teleporter_2026-12-04_16-17-00_PST.zip
```

The archive test reported no errors.

Contents included:

- `etc/pihole/pihole.toml`
- `etc/hosts`
- `etc/pihole/dhcp.leases`
- `etc/pihole/gravity.db`
- `etc/pihole/pihole-FTL.db`

Secured the archive:

```bash
sudo chown bolab15:bolab15 /mnt/pi_storage/backups/pihole/2026-12-04/pi-hole_pihole_teleporter_2026-12-04_16-17-00_PST.zip
```

```bash
chmod 600 /mnt/pi_storage/backups/pihole/2026-12-04/pi-hole_pihole_teleporter_2026-12-04_16-17-00_PST.zip
```

**Status:** Pi-hole Teleporter archive created, tested, and secured.

Note: Do not assume this archive preserves all historical query data indefinitely.

## 5. Homarr backup

### Original application data

Homarr's Docker data directory:

```text
/mnt/pi_storage/docker/homarr/
```

Relevant files:

```text
/mnt/pi_storage/docker/homarr/
├── appdata/
├── compose.yaml
└── .env
```

The `appdata` directory contained:

- SQLite database: `db/db.sqlite`
- Redis snapshot: `redis/dump.rdb`
- Trusted certificates: `trusted-certificates/`

Original appdata size was approximately 7.7 MB.

The `.env` file contains Homarr's `SECRET_ENCRYPTION_KEY`. This secret must be preserved for recovery.

### Stopping Homarr

To avoid copying database files while they were actively changing, Homarr was stopped temporarily:

```bash
docker stop homarr
```

Confirmed it was stopped:

```bash
docker ps --filter name=homarr
```

Only the table headings appeared, confirming the container was no longer running.

### Creating the backup directory

```bash
mkdir -p /mnt/pi_storage/backups/homarr/2026-12-04
```

### Copying application data

```bash
sudo cp -a /mnt/pi_storage/docker/homarr/appdata /mnt/pi_storage/backups/homarr/2026-12-04/
```

The `-a` option uses archive mode, preserving file attributes such as ownership, permissions, timestamps, and directory structure.

### Copying Docker configuration

```bash
sudo cp -a /mnt/pi_storage/docker/homarr/compose.yaml /mnt/pi_storage/backups/homarr/2026-12-04/
```

### Copying environment variables and encryption key

```bash
sudo cp -a /mnt/pi_storage/docker/homarr/.env /mnt/pi_storage/backups/homarr/2026-12-04/
```

The `.env` contents were not displayed or shared.

### Securing the backup

Changed ownership:

```bash
sudo chown -R bolab15:bolab15 /mnt/pi_storage/backups/homarr/2026-12-04
```

Removed permissions for group and other users:

```bash
chmod -R go-rwx /mnt/pi_storage/backups/homarr/2026-12-04
```

Verified the directory:

```bash
ls -lah /mnt/pi_storage/backups/homarr/2026-12-04/
```

Observed permissions:

```text
drwx------ appdata
-rw------- compose.yaml
-rw------- .env
```

Total backup size:

```text
7.7M
```

### SQLite integrity verification

Checked the copied Homarr database:

```bash
sqlite3 /mnt/pi_storage/backups/homarr/2026-12-04/appdata/db/db.sqlite "PRAGMA integrity_check;"
```

Result:

```text
ok
```

### Restarting Homarr

Restarted the container:

```bash
docker start homarr
```

Checked its status:

```bash
docker ps --filter name=homarr
```

Initial status was:

```text
Up ... (health: starting)
```

After waiting for the health check, Homarr reported:

```text
Up ... (healthy)
```

**Status:** Homarr application data and configuration copied, database integrity verified, backup permissions secured, and container successfully restarted and healthy.

## 6. Current backup verification summary

| Service | Backup created | Verification | Status |
|---|---|---|---|
| Home Assistant | SQLite database | `PRAGMA integrity_check` returned `ok` | Complete for database only |
| Pi-hole | Teleporter ZIP | `unzip -t` reported no errors | Complete |
| Homarr | Appdata, Compose, `.env` | SQLite integrity check returned `ok` | Complete |

## 7. Important security considerations

- Backup files containing configuration or secrets should have restrictive permissions.
- Homarr's `.env` contains an encryption key and must not be exposed.
- File permissions such as `600` and `700` protect against unauthorized access through normal Linux account permissions.
- These permissions do not encrypt the data on the physical HDD.
- The backups currently reside on the same external HDD as the Docker application data.
- A failure or loss of that HDD could therefore destroy both the original data and its backups.

A future improvement should be encrypted, off-device backup storage, potentially using Restic.

## 8. Next project: Automated weekly backups

Build one Bash script with separate backup functions for each service.

Proposed script location:

```text
/usr/local/sbin/homelab-backup.sh
```

Proposed systemd files:

```text
/etc/systemd/system/homelab-backup.service
/etc/systemd/system/homelab-backup.timer
```

### Planned functionality

1. Verify the external HDD is mounted before writing anything.
2. Verify the expected filesystem or UUID to avoid accidentally writing backups to the microSD card.
3. Create a dated backup directory.
4. Back up Home Assistant configuration and database safely.
5. Generate and copy the Pi-hole Teleporter archive.
6. Stop Homarr gracefully, back up its data and configuration, and restart it.
7. Check for errors and return appropriate exit statuses.
8. Log backup activity and failures.
9. Apply a sensible backup retention policy.
10. Schedule the script to run weekly using systemd.

### Learning objectives

The script will be developed incrementally, with explanations of:

- Bash syntax and shebangs
- Variables and quoting
- Directory paths and filesystem checks
- Functions
- Conditional statements (`if`, `then`, `else`)
- Exit statuses
- Loops where appropriate
- Error handling
- Traps and cleanup
- Logging
- File permissions
- systemd services and timers

Each stage will be tested before moving forward.

**Important:** No automated backup script or systemd timer has been created yet. The work so far consists of manually created and verified backups.
