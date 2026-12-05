# Raspberry Pi Homelab: Building an Automated Backup System with Bash

## Project Overview

This project walks through building an automated backup system for a Raspberry Pi homelab using Bash scripting, Linux utilities, SQLite, and Docker.

The goal is to create a script that safely backs up application configurations and databases to an external USB hard drive.

The project is designed as a learning exercise for anyone interested in:

- Linux system administration
- Bash scripting
- File permissions and security
- Filesystems and storage management
- Docker and container management
- Database backups
- Linux automation

Rather than using a prebuilt backup solution, we'll build the system incrementally and learn what each command does along the way.

**Current progress:** Home Assistant backups are automated and verified. Pi-hole and Homarr backups are the next stages.

---

# Part 1: Understanding the Backup Environment

Before writing a script, it's important to understand what we're backing up and where the data is stored.

## 1.1 Understand Your Storage

This project uses an external USB hard drive to store backups.

Example configuration:

| Setting | Example |
|---|---|
| Mount point | `/mnt/pi_storage` |
| Filesystem | ext4 |
| Drive label | `PI_STORAGE` |
| Backup directory | `/mnt/pi_storage/backups` |

Your own mount point and drive details may differ.

Start by checking whether your external drive is mounted:

```bash
findmnt /mnt/pi_storage
```

### Understanding the command

- `findmnt` displays mounted filesystem information.
- `/mnt/pi_storage` specifies the mount point to inspect.

Look for the filesystem type and mount options. In particular, `rw` means the filesystem is mounted with read/write access.

Next, inspect the backup directory:

```bash
ls -l /mnt/pi_storage/backups
```

`ls` lists directory contents, while `-l` displays detailed information such as ownership, permissions, file sizes, and timestamps.

Create a backup directory structure if one doesn't already exist:

```bash
mkdir -p /mnt/pi_storage/backups/homeassistant
mkdir -p /mnt/pi_storage/backups/pihole
mkdir -p /mnt/pi_storage/backups/homarr
```

The `-p` option creates missing parent directories and avoids an error if a directory already exists.

---

# Part 2: Creating Your First Bash Script

## 2.1 Understand What Bash Is

Bash stands for *Bourne Again Shell*.

It is both:
- A command-line shell used to interact with Linux.
- A scripting language used to automate commands and system tasks.

Instead of manually entering several commands every time you want to perform a backup, you can put them into a script and execute them together.

Check where Bash is installed:

```bash
which bash
```

Example output:

```text
/usr/bin/bash
```

## 2.2 Create the Script

We'll store system administration scripts in `/usr/local/sbin`.

Open a new file using Nano:

```bash
sudo nano /usr/local/sbin/homelab-backup.sh
```

### Understanding the command

- `sudo` runs the command with administrator privileges.
- `nano` is a terminal-based text editor.
- `/usr/local/sbin/` is a conventional location for locally installed system administration scripts.
- `homelab-backup.sh` is the filename.
- `.sh` is a common filename extension for shell scripts.

Start with:

```bash
#!/usr/bin/bash

# Weekly backup script for Raspberry Pi HomeLab

echo "Starting Raspberry Pi Homelab Backup..."
```

### Understanding the script

**Shebang:**

```bash
#!/usr/bin/bash
```

The `#!` at the beginning tells Linux which interpreter should execute the script.

**Comment:**

```bash
# Weekly backup script for Raspberry Pi HomeLab
```

The `#` marks a comment. Bash ignores comments during execution.

**Echo:**

```bash
echo "Starting Raspberry Pi Homelab Backup..."
```

`echo` prints text to the terminal.

Save in Nano with `Ctrl+O`, press Enter, and exit using `Ctrl+X`.

## 2.3 Set Script Permissions

New files aren't necessarily executable.

Run:

```bash
sudo chmod 750 /usr/local/sbin/homelab-backup.sh
```

`chmod` changes file permissions.

Linux permission numbers are based on three values:

| Number | Permission |
|---|---|
| 4 | Read |
| 2 | Write |
| 1 | Execute |

These values are added together:

- `7` = read, write, execute.
- `5` = read and execute.
- `0` = no permissions.

Therefore, `750` means:

| User category | Permissions |
|---|---|
| Owner | Full access |
| Group | Read and execute |
| Others | No access |

Test the script:

```bash
sudo /usr/local/sbin/homelab-backup.sh
```

You should see:

```text
Starting Raspberry Pi Homelab Backup...
```

Congratulations: you've created and executed your first Bash script.

---

# Part 3: Using Variables and Dates

A backup system should organize backups by date rather than repeatedly overwriting one file.

Bash variables allow us to store information and reuse it throughout the script.

## 3.1 Create a Date Variable

Add this to the script:

```bash
BACKUP_DATE=$(date +%Y-%m-%d)
```

### Understanding the syntax

`BACKUP_DATE` is the variable name.

The `=` assigns a value to the variable. Bash does not use spaces around the equals sign when assigning variables.

`$(...)` is called command substitution. It executes the command inside the parentheses and stores the output.

`date` retrieves the current date.

The formatting options are:

| Format | Meaning |
|---|---|
| `%Y` | Four-digit year |
| `%m` | Two-digit month |
| `%d` | Two-digit day |

For example:

```text
2026-12-05
```

To display the variable:

```bash
echo "$BACKUP_DATE"
```

The `$` tells Bash to expand the variable and display its stored value.

Compare:

```bash
echo "BACKUP_DATE"
```

This prints the literal text `BACKUP_DATE`.

```bash
echo "$BACKUP_DATE"
```

This prints the value stored in the variable.

## 3.2 Create a Backup Root Variable

Add:

```bash
BACKUP_ROOT="/mnt/pi_storage/backups"
```

This stores the main backup directory.

Now create a dated Home Assistant backup path:

```bash
HA_BACKUP_DIR="$BACKUP_ROOT/homeassistant/$BACKUP_DATE"
```

For example, this expands to:

```text
/mnt/pi_storage/backups/homeassistant/2026-12-05
```

Create the directory:

```bash
mkdir -p "$HA_BACKUP_DIR"
```

The quotation marks protect the path from being split into multiple arguments if it contains spaces.

---

# Part 4: Protecting Against Storage Failures

One of the most important parts of a backup script is ensuring that backups go to the correct drive.

Imagine the USB hard drive becomes disconnected.

If the script blindly writes to `/mnt/pi_storage`, Linux could write to the underlying microSD filesystem instead. This could fill the system's limited storage without you realizing it.

We'll add two safety checks.

## 4.1 Check That the Drive Is Mounted

Add:

```bash
if ! mountpoint -q /mnt/pi_storage; then
    echo "ERROR: External backup drive is not mounted. Stopping."
    exit 1
fi
```

### Understanding conditional statements

Bash uses `if` statements to make decisions.

The structure is:

```bash
if condition; then
    commands
else
    commands
fi
```

In our example:

- `mountpoint` checks whether the specified path is a mount point.
- `-q` suppresses normal output.
- `!` reverses the command's result.
- `then` begins the commands to execute if the condition is true.
- `exit 1` terminates the script with an error status.
- `fi` closes the conditional.

Linux commands communicate success or failure using exit codes:

- `0` means success.
- A nonzero value means failure.

You can inspect the previous command's exit code using:

```bash
echo $?
```

## 4.2 Verify the Correct Drive Using Its UUID

A mounted filesystem isn't necessarily the correct filesystem.

To identify your drive, run:

```bash
findmnt -n -o UUID --target /mnt/pi_storage
```

This displays the UUID of the filesystem mounted at that location.

The UUID is a unique filesystem identifier.

Store your expected UUID:

```bash
EXPECTED_UUID="YOUR-EXTERNAL-DRIVE-UUID"
```

Retrieve the mounted drive's UUID:

```bash
DRIVE_UUID=$(findmnt -n -o UUID --target /mnt/pi_storage)
```

Compare them:

```bash
if [[ "$DRIVE_UUID" != "$EXPECTED_UUID" ]]; then
    echo "ERROR: Wrong drive mounted at /mnt/pi_storage. Stopping."
    exit 1
fi
```

### Understanding `[[ ]]`

`[[ ... ]]` is Bash's conditional testing syntax.

`!=` means "not equal."

The script compares the UUID currently mounted against the UUID we expect.

If they don't match, the script stops rather than risking a backup to the wrong filesystem.

---

# Part 5: Securing Backup Files

Backups often contain more sensitive information than the original application itself.

For example, Home Assistant may contain:

- Authentication information
- API tokens
- Integration credentials
- Network information
- Secrets and passwords

Linux provides a mechanism called `umask` to control the default permissions of newly created files and directories.

## 5.1 Understand Umask

Check your current setting:

```bash
umask
```

An example result is:

```text
0002
```

A umask is a permission restriction applied when new files and directories are created.

A typical `0002` setting allows group write access and can result in files with permissions `664`.

For private backups, we want:

```bash
umask 077
```

Add this near the beginning of your script, immediately after the comments.

```bash
umask 077
```

This results in the following typical permissions:

| Object | Permissions |
|---|---|
| Files | `600` |
| Directories | `700` |

`600` means only the owner can read and write.

`700` means only the owner can read, write, and access the directory.

Because the script runs with `sudo`, the files will be owned by `root`.

**Important:** `umask` affects newly created files and directories. It does not automatically change the permissions of existing files.

---

# Part 6: Backing Up Home Assistant

Home Assistant has three important backup components in this project:

1. Its SQLite database.
2. Its configuration directory.
3. Its Docker Compose file.

We'll handle each separately.

## 6.1 Define the Home Assistant Paths

Add these variables:

```bash
HA_BACKUP_DIR="$BACKUP_ROOT/homeassistant/$BACKUP_DATE"

HA_CONFIG_SOURCE="/mnt/pi_storage/docker/homeassistant/config"

HA_DB_SOURCE="/mnt/pi_storage/docker/homeassistant/config/home-assistant_v2.db"

HA_DB_BACKUP="$HA_BACKUP_DIR/home-assistant_v2.db"
```

These variables identify the source data and the destination backup directory.

Keeping paths in variables makes the script easier to maintain and reduces repeated typing.

## 6.2 Back Up the SQLite Database

Home Assistant uses SQLite for its history database.

A common mistake is copying an active database directly with `cp`.

SQLite can use a Write-Ahead Log (WAL), meaning some recent database changes may still be stored outside the main database file.

Instead, use SQLite's built-in backup mechanism.

Install the SQLite command-line utility if necessary:

```bash
sudo apt install sqlite3
```

The backup command is:

```bash
sqlite3 "$HA_DB_SOURCE" ".backup '$HA_DB_BACKUP'"
```

### Understanding the command

- `sqlite3` launches the SQLite command-line program.
- `"$HA_DB_SOURCE"` identifies the database to open.
- `.backup` is an SQLite command that creates a consistent database backup.
- `'$HA_DB_BACKUP'` specifies the destination file.

Add error handling:

```bash
if sqlite3 "$HA_DB_SOURCE" ".backup '$HA_DB_BACKUP'"; then
    echo "Home Assistant database backup completed successfully."
else
    echo "ERROR: Home Assistant database backup failed."
    exit 1
fi
```

This ensures the script stops if the database backup fails.

## 6.3 Back Up the Configuration Directory

The configuration directory contains YAML files, integrations, automations, scenes, secrets, and other important data.

We don't need to include the live database again because it is backed up separately.

Define the source:

```bash
HA_CONFIG_SOURCE="/mnt/pi_storage/docker/homeassistant/config"
```

Create the archive:

```bash
tar -C "$HA_CONFIG_SOURCE" \
    --exclude='./home-assistant_v2.db' \
    --exclude='./home-assistant_v2.db-wal' \
    --exclude='./home-assistant_v2.db-shm' \
    --exclude='./.ha_run.lock' \
    --exclude='./home-assistant.log*' \
    -czf "$HA_BACKUP_DIR/homeassistant-config.tar.gz" .
```

### Understanding Tar

`tar` is a Linux utility for creating and extracting archives.

| Option | Meaning |
|---|---|
| `-C` | Change directory before processing |
| `--exclude` | Exclude specified files |
| `-c` | Create an archive |
| `-z` | Compress using gzip |
| `-f` | Specify the archive filename |
| `.` | Include the current directory contents |

The backslash (`\`) at the end of a line allows a command to continue onto the next line.

The archive includes important files such as:

```text
configuration.yaml
automations.yaml
scripts.yaml
scenes.yaml
secrets.yaml
.storage/
blueprints/
```

The live database, WAL, SHM, lock file, and logs are excluded.

## 6.4 Back Up the Docker Compose File

Docker Compose files describe how Docker containers are configured and started.

For this project, the Home Assistant Compose file is stored separately from its configuration directory.

Define the source and destination:

```bash
HA_COMPOSE_SOURCE="/mnt/pi_storage/docker/homeassistant/compose.yaml"

HA_COMPOSE_BACKUP="$HA_BACKUP_DIR/compose.yaml"
```

Copy the file:

```bash
if cp "$HA_COMPOSE_SOURCE" "$HA_COMPOSE_BACKUP"; then
    echo "Home Assistant Compose file backup completed successfully."
else
    echo "ERROR: Home Assistant Compose file backup failed."
    exit 1
fi
```

`cp` copies the source file to the destination.

The conditional ensures the script stops if the copy fails.

---

# Part 7: Testing the Script

Never assume a script works simply because it was saved successfully.

Test it in stages.

## 7.1 Check Bash Syntax

Run:

```bash
sudo bash -n /usr/local/sbin/homelab-backup.sh
```

### Understanding `-n`

The `-n` option tells Bash to read the script and check its syntax without executing it.

No output normally means the syntax check passed.

This does not guarantee that every command will work when executed; it only checks Bash syntax.

## 7.2 Execute the Script

Run:

```bash
sudo /usr/local/sbin/homelab-backup.sh
```

Expected output:

```text
Starting Raspberry Pi Homelab Backup for YYYY-MM-DD

Home Assistant Compose file backup completed successfully.

Home Assistant database backup completed successfully.

Home Assistant configuration backup completed successfully.
```

## 7.3 Verify the Backup Files

List the files:

```bash
sudo ls -l /mnt/pi_storage/backups/homeassistant/$(date +%Y-%m-%d)
```

Expected contents:

```text
compose.yaml
home-assistant_v2.db
homeassistant-config.tar.gz
```

Check the permissions.

The files should show:

```text
-rw-------
```

Check the directory itself:

```bash
sudo ls -ld /mnt/pi_storage/backups/homeassistant/$(date +%Y-%m-%d)
```

Expected permissions:

```text
drwx------
```

## 7.4 Verify Database Integrity

SQLite provides a built-in integrity check:

```bash
sudo sqlite3 /path/to/backup/home-assistant_v2.db "PRAGMA integrity_check;"
```

Expected output:

```text
ok
```

This indicates that SQLite found no database integrity errors.

## 7.5 Inspect the Archive

Use:

```bash
tar -tzf /path/to/homeassistant-config.tar.gz
```

This lists the contents of the archive without extracting it.

The options mean:

- `-t` lists archive contents.
- `-z` handles gzip compression.
- `-f` specifies the archive file.

Review the contents to ensure the expected configuration files are present.

---

# Part 8: Current Project Status

The Home Assistant portion of the backup script is implemented and tested.

It currently:

- Checks that the external HDD is mounted.
- Verifies the expected drive UUID.
- Creates date-based backup directories.
- Uses restrictive default permissions with `umask 077`.
- Creates a consistent SQLite database backup.
- Archives Home Assistant configuration files.
- Copies the Docker Compose configuration.
- Stops execution if a backup operation fails.

The backup directory structure looks like:

```text
/mnt/pi_storage/backups/
└── homeassistant/
    └── YYYY-MM-DD/
        ├── compose.yaml
        ├── home-assistant_v2.db
        └── homeassistant-config.tar.gz
```

---

# Part 9: What Comes Next?

The next stages will expand the script to cover the rest of the homelab.

- [ ] Add Pi-hole Teleporter backups.
- [ ] Add Homarr backups, including its application data and Docker configuration.
- [ ] Stop Homarr temporarily while backing up its SQLite database.
- [ ] Ensure containers restart even if a backup operation fails.
- [ ] Add validation and logging.
- [ ] Verify all backup archives and databases.
- [ ] Configure a weekly systemd service and timer.
- [ ] Implement backup retention.
- [ ] Investigate encrypted off-device backups using Restic.

## Final Learning Goal

By the end of this project, the objective is to have a reliable automated backup system and understand the Linux concepts behind it.

The emphasis is on learning by building: understand each command, test each component, verify the output, and only then move on to the next stage.
