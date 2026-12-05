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
    └── 
