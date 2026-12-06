# Raspberry Pi Homelab: Building an Automated Backup Script

## Project Overview

In this project, I built a Bash backup script for my Raspberry Pi homelab. The goal was to create a repeatable backup process for three Docker applications:

- **Home Assistant** – Home automation platform
- **Pi-hole** – Network-wide DNS filtering and ad blocking
- **Homarr** – Homelab dashboard

The backups are stored on an external USB hard drive rather than the Raspberry Pi's microSD card.

This project was also an opportunity to learn Linux system administration, Bash scripting, Docker, file permissions, SQLite, and backup verification.

### System Environment

| Component | Details |
|---|---|
| Operating system | Debian GNU/Linux 13 (Trixie) |
| Hostname | BoLab |
| Backup drive | External USB HDD |
| Filesystem | ext4 |
| Backup mount point | `/mnt/pi_storage` |
| Backup root | `/mnt/pi_storage/backups` |
| Docker data root | `/mnt/pi_storage/docker/engine` |
| Backup script | `/usr/local/sbin/homelab-backup.sh` |
| Shell | Bash |

---

# Part 1 – Understanding the Backup Strategy

Before writing the script, I identified where each application stores its persistent data.

### Home Assistant

- Configuration: `/mnt/pi_storage/docker/homeassistant/config`
- Database: `home-assistant_v2.db`
- Docker Compose file: `/mnt/pi_storage/docker/homeassistant/compose.yaml`

The Home Assistant database uses SQLite. Copying a live database file directly can produce an inconsistent backup because SQLite may also be using WAL and SHM files.

Instead, I used SQLite's built-in backup function.

### Pi-hole

- Configuration: `/mnt/pi_storage/docker/pihole`
- Docker Compose file: `/mnt/pi_storage/docker/pihole/compose.yaml`

Pi-hole provides a built-in export utility called Teleporter. This creates a ZIP archive containing configuration and related data.

### Homarr

- Application data: `/mnt/pi_storage/docker/homarr/appdata`
- Docker Compose file: `/mnt/pi_storage/docker/homarr/compose.yaml`
- Environment file: `/mnt/pi_storage/docker/homarr/.env`

Homarr uses SQLite and Redis data. To obtain a consistent copy, I stop the container before copying its application data.

**Important:** Homarr's `.env` file contains a sensitive encryption key. It must be included in the backup but protected with restrictive permissions.

---

# Part 2 – Creating the Backup Script

The script is stored at:

`/usr/local/sbin/homelab-backup.sh`

I created it using Nano:

```bash
sudo nano /usr/local/sbin/homelab-backup.sh
```

The first line identifies Bash as the interpreter:

```bash
#!/usr/bin/bash
```

This is called a shebang.

## 2.1 – Set restrictive default permissions

```bash
umask 077
```

`umask` controls the default permissions assigned to newly created files and directories.

`077` prevents group and other users from receiving permissions by default.

This is particularly important because the backups contain configuration files, authentication information, and secrets.

## 2.2 – Create date-based backup paths

```bash
BACKUP_DATE=$(date +%Y-%m-%d)

BACKUP_ROOT="/mnt/pi_storage/backups"
```

Explanation:

- `BACKUP_DATE` stores the current date.
- `$(...)` is command substitution. It runs the command inside the parentheses and captures its output.
- `date +%Y-%m-%d` formats the date as year-month-day.
- `BACKUP_ROOT` defines the main backup directory.

For example, a backup created on December 5, 2026, is stored under:

```text
/mnt/pi_storage/backups/
```

with dated application folders beneath it.

## 2.3 – Confirm the external drive is mounted

```bash
if ! mountpoint -q /mnt/pi_storage; then
    echo "ERROR: External backup drive is not mounted. Stopping."
    exit 1
fi
```

Explanation:

- `mountpoint` checks whether a directory is a mount point.
- `-q` means quiet mode.
- `!` reverses the result.
- `if` starts a conditional statement.
- `then` introduces the commands to run if the condition is true.
- `exit 1` terminates the script with an error status.

This prevents backups from accidentally being written to the Raspberry Pi's microSD card if the external drive is disconnected.

## 2.4 – Verify the correct drive using its UUID

```bash
EXPECTED_UUID="8f5c89d0-54de-4528-9072-cb3d970eb403"

DRIVE_UUID=$(findmnt -n -o UUID --target /mnt/pi_storage)

if [[ "$DRIVE_UUID" != "$EXPECTED_UUID" ]]; then
    echo "ERROR: Wrong drive mounted at /mnt/pi_storage. Stopping."
    exit 1
fi
```

The UUID is a unique identifier for the filesystem.

- `findmnt` displays mounted filesystem information.
- `-n` suppresses the header.
- `-o UUID` requests the filesystem UUID.
- `--target` identifies the mount point.
- `[[ ... ]]` is Bash's conditional test syntax.
- `!=` means not equal.

This is an additional safety check: even if another drive is mounted at `/mnt/pi_storage`, the script refuses to proceed unless its UUID matches the expected backup drive.

---

# Part 3 – Home Assistant Backup

## 3.1 – Define the backup variables

```bash
HA_BACKUP_DIR="$BACKUP_ROOT/homeassistant/$BACKUP_DATE"

HA_CONFIG_SOURCE="/mnt/pi_storage/docker/homeassistant/config"

HA_DB_SOURCE="/mnt/pi_storage/docker/homeassistant/config/home-assistant_v2.db"

HA_DB_BACKUP="$HA_BACKUP_DIR/home-assistant_v2.db"

HA_COMPOSE_SOURCE="/mnt/pi_storage/docker/homeassistant/compose.yaml"

HA_COMPOSE_BACKUP="$HA_BACKUP_DIR/compose.yaml"
```

These variables separate source locations from destination locations.

This makes the script easier to read and maintain.

## 3.2 – Create the dated backup directory

```bash
mkdir -p "$HA_BACKUP_DIR"
```

`mkdir` creates a directory.

`-p` creates missing parent directories and avoids an error if the directory already exists.

## 3.3 – Back up the Compose file

```bash
if cp "$HA_COMPOSE_SOURCE" "$HA_COMPOSE_BACKUP"; then
    echo "Home Assistant Compose file backup completed successfully."
else
    echo "ERROR: Home Assistant Compose file backup failed."
    exit 1
fi
```

`cp` copies the original Compose file to the backup directory.

The `if` statement checks whether the command succeeded.

## 3.4 – Back up the SQLite database

```bash
if sqlite3 "$HA_DB_SOURCE" ".backup '$HA_DB_BACKUP'"; then
    echo "Home Assistant database backup completed successfully."
else
    echo "ERROR: Home Assistant database backup failed."
    exit 1
fi
```

This uses SQLite's built-in `.backup` command.

Unlike a simple file copy, SQLite's backup mechanism is designed to create a consistent database backup while the application is using the database.

## 3.5 – Archive the configuration

```bash
if tar -C "$HA_CONFIG_SOURCE" \
    --exclude='./home-assistant_v2.db' \
    --exclude='./home-assistant_v2.db-wal' \
    --exclude='./home-assistant_v2.db-shm' \
    --exclude='./.ha_run.lock' \
    --exclude='./home-assistant.log*' \
    -czf "$HA_BACKUP_DIR/homeassistant-config.tar.gz" .; then
    echo "Home Assistant configuration backup completed successfully."
else
    echo "ERROR: Home Assistant configuration backup failed."
    exit 1
fi
```

Explanation:

- `tar` creates an archive.
- `-C` changes to the specified source directory before archiving.
- `--exclude` skips specified files.
- `-c` creates a new archive.
- `-z` compresses it using gzip.
- `-f` specifies the archive filename.
- `.` means archive the current directory contents.

The live SQLite database, WAL, SHM, lock file, and logs are excluded because the database has already been backed up separately.

---

# Part 4 – Pi-hole Backup

## 4.1 – Define Pi-hole backup variables

```bash
PIHOLE_BACKUP_DIR="$BACKUP_ROOT/pihole/$BACKUP_DATE"

PIHOLE_COMPOSE_SOURCE="/mnt/pi_storage/docker/pihole/compose.yaml"

PIHOLE_COMPOSE_BACKUP="$PIHOLE_BACKUP_DIR/compose.yaml"

mkdir -p "$PIHOLE_BACKUP_DIR"
```

This defines where Pi-hole backups are stored and creates the dated directory.

## 4.2 – Back up the Compose file

```bash
if cp "$PIHOLE_COMPOSE_SOURCE" "$PIHOLE_COMPOSE_BACKUP"; then
    echo "Pi-hole Compose file backup completed successfully."
else
    echo "ERROR: Pi-hole Compose file backup failed."
    exit 1
fi
```

## 4.3 – Generate a Teleporter archive

```bash
if docker exec -w /tmp pihole pihole-FTL --teleporter; then
    echo "Pi-hole Teleporter export completed successfully."
else
    echo "ERROR: Pi-hole Teleporter export failed."
    exit 1
fi
```

Explanation:

- `docker exec` executes a command inside an existing container.
- `-w /tmp` sets the working directory inside the container.
- `pihole` is the container name.
- `pihole-FTL --teleporter` invokes Pi-hole's export utility.

The export creates a ZIP archive inside the container's `/tmp` directory.

## 4.4 – Find the newest Teleporter archive

```bash
PIHOLE_ARCHIVE=$(docker exec pihole sh -c 'ls -1t /tmp/pi-hole_pihole_teleporter_*.zip | head -n 1')
```

Explanation:

- `docker exec` runs a command inside the Pi-hole container.
- `sh -c` executes the quoted shell command.
- `ls -1t` lists matching files, newest first.
- `head -n 1` selects the first result.
- `$(...)` captures the output into a Bash variable.

## 4.5 – Confirm the archive exists

```bash
if [[ -z "$PIHOLE_ARCHIVE" ]]; then
    echo "ERROR: Could not find Pi-hole Teleporter archive."
    exit 1
fi
```

`-z` checks whether a string is empty.

This prevents the script from attempting to copy an archive that was not found.

## 4.6 – Copy the archive to the backup drive

```bash
PIHOLE_BACKUP_ARCHIVE="$PIHOLE_BACKUP_DIR/${PIHOLE_ARCHIVE##*/}"

if docker cp "pihole:$PIHOLE_ARCHIVE" "$PIHOLE_BACKUP_ARCHIVE"; then
    echo "Pi-hole Teleporter archive copied successfully."
else
    echo "ERROR: Pi-hole Teleporter archive copy failed."
    exit 1
fi
```

`docker cp` copies files between a container and the host.

The Bash expression:

```bash
${PIHOLE_ARCHIVE##*/}
```

removes the directory portion of the path, leaving only the filename.

## 4.7 – Secure and verify the ZIP archive

```bash
if ! chmod 600 "$PIHOLE_BACKUP_ARCHIVE"; then
    echo "ERROR: Could not secure Pi-hole backup archive permissions."
    exit 1
fi

if unzip -t "$PIHOLE_BACKUP_ARCHIVE" > /dev/null; then
    echo "Pi-hole Teleporter archive integrity check passed."
else
    echo "ERROR: Pi-hole Teleporter archive integrity check failed."
    exit 1
fi
```

`chmod 600` gives the owner read and write permissions while denying access to group and other users.

`unzip -t` tests the ZIP archive's integrity.

`> /dev/null` discards the detailed test output while preserving the command's success or failure status.

**Note:** During testing, Pi-hole Teleporter printed a warning:

```text
Trying to free NULL pointer in readEnvValue()
```

The export still completed and the ZIP integrity test passed. The warning remains something to investigate rather than assume harmless.

---

# Part 5 – Homarr Backup

Homarr required additional care because its application data includes a SQLite database and Redis data.

The container is stopped during the copy to avoid backing up files while they are actively changing.

## 5.1 – Define Homarr backup variables

```bash
HOMARR_BACKUP_DIR="$BACKUP_ROOT/homarr/$BACKUP_DATE"

HOMARR_APPDATA_SOURCE="/mnt/pi_storage/docker/homarr/appdata"

HOMARR_COMPOSE_SOURCE="/mnt/pi_storage/docker/homarr/compose.yaml"

HOMARR_ENV_SOURCE="/mnt/pi_storage/docker/homarr/.env"

mkdir -p "$HOMARR_BACKUP_DIR"
```

These variables define the source and destination locations.

## 5.2 – Create a restart function

```bash
HOMARR_STOPPED=0

restart_homarr() {
    if [[ "$HOMARR_STOPPED" -eq 1 ]]; then
        echo "Restarting Homarr..."
        if docker start homarr; then
            HOMARR_STOPPED=0
            echo "Homarr restarted successfully."
        else
            echo "ERROR: Failed to restart Homarr."
        fi
    fi
}

trap restart_homarr EXIT
```

This was one of the most important Bash concepts learned during the project.

A function is a named group of commands.

`restart_homarr()` defines a function that starts the Homarr container if the script previously stopped it.

`trap restart_homarr EXIT` tells Bash to execute that function whenever the script exits.

This helps prevent Homarr from remaining stopped if a later backup operation fails.

`HOMARR_STOPPED` is a status variable:

- `0` means the script has not successfully stopped Homarr.
- `1` means it has stopped Homarr and should attempt to restart it.

## 5.3 – Stop Homarr

```bash
if docker stop homarr; then
    HOMARR_STOPPED=1
    echo "Homarr stopped successfully for backup."
else
    echo "ERROR: Could not stop Homarr for backup."
    exit 1
fi
```

`docker stop` asks Docker to stop the container gracefully.

Only after Docker reports success does the script set `HOMARR_STOPPED=1`.

## 5.4 – Copy appdata

```bash
if cp -a "$HOMARR_APPDATA_SOURCE/." "$HOMARR_BACKUP_DIR/"; then
    echo "Homarr appdata backup completed successfully."
else
    echo "ERROR: Homarr appdata backup failed."
    exit 1
fi
```

`cp -a` copies files and directories in archive mode, preserving attributes such as ownership, permissions, and timestamps.

The `/.` at the end of the source path is important.

It means copy the contents of the appdata directory, including hidden files, directly into the dated backup directory.

The resulting structure is:

```text
homarr/
└── 2026-12-05/
    ├── db/
    ├── redis/
    ├── trusted-certificates/
    ├── compose.yaml
    └── .env
```

## 5.5 – Copy the Compose file

```bash
if cp "$HOMARR_COMPOSE_SOURCE" "$HOMARR_BACKUP_DIR/compose.yaml"; then
    echo "Homarr Compose file backup completed successfully."
else
    echo "ERROR: Homarr Compose file backup failed."
    exit 1
fi
```

This preserves the Docker configuration needed to recreate the service.

## 5.6 – Copy the environment file

```bash
if cp "$HOMARR_ENV_SOURCE" "$HOMARR_BACKUP_DIR/.env"; then
    echo "Homarr environment file backup completed successfully."
else
    echo "ERROR: Homarr environment file backup failed."
    exit 1
fi
```

The `.env` file contains Homarr's encryption key.

It is necessary for a proper restoration, but it must remain private.

Never publish this file to GitHub.

## 5.7 – Secure the backup directory

```bash
if ! chmod -R go-rwx "$HOMARR_BACKUP_DIR"; then
    echo "ERROR: Could not secure Homarr backup permissions."
    exit 1
fi

if ! chmod 600 "$HOMARR_BACKUP_DIR/.env"; then
    echo "ERROR: Could not secure Homarr environment file permissions."
    exit 1
fi

echo "Homarr backup permissions secured."
```

Explanation:

- `chmod` changes filesystem permissions.
- `-R` applies changes recursively.
- `go-rwx` removes read, write, and execute permissions from group and other users.
- `600` gives the owner read/write access to `.env` only.

## 5.8 – Check the SQLite database

```bash
if sqlite3 "$HOMARR_BACKUP_DIR/db/db.sqlite" "PRAGMA integrity_check;" | grep -qx "ok"; then
    echo "Homarr database integrity check passed."
else
    echo "ERROR: Homarr database integrity check failed."
    exit 1
fi
```

Explanation:

- `sqlite3` opens the copied database.
- `PRAGMA integrity_check;` asks SQLite to examine its internal structure.
- `|` sends the output to another command.
- `grep -q` searches quietly.
- `-x` requires the complete line to match.
- `ok` is the expected successful result.

The backup is accepted only when SQLite returns exactly `ok`.

After the script finishes, the EXIT trap attempts to restart Homarr.

---

# Part 6 – Checking and Running the Script

## 6.1 – Check Bash syntax

Before executing a script, it is good practice to check its syntax.

```bash
sudo bash -n /usr/local/sbin/homelab-backup.sh
```

Explanation:

- `bash` invokes the Bash interpreter.
- `-n` checks syntax without executing the script.
- No output means Bash found no syntax errors.

This check does not stop containers or create backups.

## 6.2 – Execute the backup

```bash
sudo /usr/local/sbin/homelab-backup.sh
```

`sudo` runs the script with administrator privileges.

The script then performs all three application backups.

## 6.3 – Verify Homarr is healthy

```bash
sudo docker ps --filter name=homarr
```

Look for:

```text
Up ... (healthy)
```

in the STATUS column.

This confirms Docker reports the container as healthy after the backup.

---

# Part 7 – Troubleshooting and Lessons Learned

This project involved several errors that helped reinforce important Bash and Linux concepts.

### Problem 1 – Incorrect Homarr database path

The first integrity check used:

```bash
"$HOMARR_BACKUP_DIR/appdata/db/db.sqlite"
```

However, the backup contained the contents of appdata directly inside the dated directory.

The correct path was:

```bash
"$HOMARR_BACKUP_DIR/db/db.sqlite"
```

I verified the actual file location with:

```bash
sudo ls -lah /mnt/pi_storage/backups/homarr/2026-12-05/
```

Then tested the database manually:

```bash
sudo sqlite3 /mnt/pi_storage/backups/homarr/2026-12-05/db/db.sqlite "PRAGMA integrity_check;"
```

SQLite returned:

```text
ok
```

**Lesson:** Never assume a backup directory structure. Inspect the actual files and verify paths.

### Problem 2 – Restart function typo

The original script attempted to call:

```text
restart_homarar
```

But the function was named:

```bash
restart_homarr()
```

Bash requires function names to match exactly.

**Lesson:** Small spelling mistakes in function names can break automation, even when the rest of the script works.

### Problem 3 – Empty directory error

The script initially reported:

```text
mkdir: cannot create directory '': No such file or directory
```

We inspected all `mkdir` commands and the variables used to construct their paths.

The Homarr backup variables were subsequently rebuilt and checked.

**Lesson:** An empty variable can cause a command to receive an empty path. Inspect variable assignments and their usage when troubleshooting shell scripts.

### Problem 4 – File permissions after Docker copy

The Pi-hole Teleporter archive initially retained permissions from inside the container.

Even though `umask 077` was set, `docker cp` preserved the original file permissions.

We fixed this by explicitly applying:

```bash
chmod 600 "$PIHOLE_BACKUP_ARCHIVE"
```

**Lesson:** Do not assume `umask` protects every copied file. Check permissions after copying, especially when using Docker.

---

# Part 8 – Final Results

The final backup execution completed successfully on December 5, 2026.

### Results

| Application | Backup operation | Verification |
|---|---|---|
| Home Assistant | Compose, SQLite and configuration archive | Commands succeeded |
| Pi-hole | Compose and Teleporter ZIP | ZIP integrity passed |
| Homarr | Appdata, Compose and `.env` | SQLite integrity passed |
| Homarr restart | Automatic restart using Bash trap | Healthy |

The final Homarr output included:

```text
Homarr backup permissions secured.
Homarr database integrity check passed.
Restarting Homarr...
homarr
Homarr restarted successfully.
```

A subsequent Docker status check confirmed Homarr was healthy.

## What I Learned

Through this project, I gained practical experience with:

- Bash variables and command substitution
- Quoting paths and handling filenames
- Conditional statements and exit codes
- Functions and traps
- Linux filesystem permissions
- Docker container management
- Docker Compose configuration
- SQLite backup and integrity checking
- Tar archives and ZIP verification
- Filesystem mounts and UUID verification
- Troubleshooting shell scripts

Most importantly, I learned that a backup script should not simply copy files. It should verify its destination, handle application data safely, protect sensitive information, check backup integrity, and recover services after the backup process.

---

# Future Improvements

This is a working first version, not yet a complete disaster-recovery solution.

Planned improvements:

1. Add logging with timestamps.
2. Add a clear final success/failure report.
3. Schedule automatic weekly execution using a systemd timer.
4. Implement backup retention so old backups do not fill the HDD.
5. Add encrypted off-device backups using Restic.
6. Test a complete restoration of each application.
7. Investigate the Pi-hole Teleporter warning.
8. Improve failure handling and ensure restart failures are clearly reported.

**Important backup limitation:** The backups currently reside on the same external HDD as the Docker application data. They protect against some application and microSD failures, but not against failure or loss of the external HDD. An additional encrypted off-device copy is needed for stronger disaster recovery.
