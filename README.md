# Raspberry Pi Home Server

A Raspberry Pi 3 B+ home server running **Home Assistant** and **Pi-hole** using Docker. The system uses an external 1 TB hard drive for Docker storage and application data, keeping the Raspberry Pi's SD card dedicated primarily to the operating system.

## Hardware

- **Computer:** Raspberry Pi 3 Model B+
- **Operating System:** Raspberry Pi OS 64-bit (Debian 13 Trixie)
- **System Storage:** 16 GB microSD card
- **External Storage:** Seagate 1 TB USB hard drive (ext4)
- **Management Computer:** MacBook Air
- **Router:** TP-Link AX3000 4-Stream Wi-Fi 6 Router
- **Internet Provider:** Spectrum

## Software & Services

| Software | Purpose |
| --- | --- |
| Docker | Runs applications in containers |
| Docker Compose | Manages application containers |
| Home Assistant | Smart home automation and device management |
| Pi-hole | Network-wide DNS filtering and ad blocking |

## Network Configuration

| Setting | Value |
| --- | --- |
| Raspberry Pi Hostname | `<your_hostname>` |
| Raspberry Pi IP | `<pi_ip_address>` |
| Pi-hole Dashboard | `http://<pi_ip_address>/admin` |
| Home Assistant | `http://<pi_ip_address>:8123` |
| Pi-hole DNS | `<pi_ip_address>` |
| Time Zone | `America/Los_Angeles` |

The router has a DHCP reservation for the Raspberry Pi and distributes Pi-hole as the primary DNS server to network devices.

## Storage Layout

The external hard drive is mounted at:

`/mnt/pi_storage`

Docker and application data are stored on the external drive rather than the SD card.

```text
/mnt/pi_storage/
├── docker/
│   ├── engine/             # Docker data
│   ├── containerd/         # Container runtime data
│   ├── homeassistant/
│   │   ├── config/         # Home Assistant configuration
│   │   └── compose.yaml
│   └── pihole/
│       ├── etc-pihole/     # Pi-hole persistent data
│       ├── etc-dnsmasq.d/  # DNS configuration
│       └── compose.yaml
└── backups/                # Backup storage
```

The external drive is configured to mount automatically at startup. Docker and containerd are configured to start only after the drive is mounted.

## Current Status

- Docker installed and running.
- Docker storage relocated to the external hard drive.
- Home Assistant running in Docker.
- Pi-hole running in Docker.
- Pi-hole DNS filtering tested successfully.
- Mac configured to use Pi-hole.
- Router configured to distribute Pi-hole DNS.
- Raspberry Pi IP address reserved in the router.

## Future Plans

- Add a Zigbee USB coordinator.
