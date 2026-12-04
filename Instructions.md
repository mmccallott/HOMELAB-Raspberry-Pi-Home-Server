# Raspberry Pi Home Server — Build Guide

This guide documents the setup of a Raspberry Pi 3 B+ home server running Home Assistant and Pi-hole with Docker. Application data and Docker storage are located on an external 1 TB USB hard drive.

The Raspberry Pi is managed remotely from a MacBook Air over SSH.

---

## 1. Hardware and Operating System

### Hardware

- Raspberry Pi 3 Model B+
- 16 GB microSD card
- Seagate 1 TB USB external hard drive
- MacBook Air for remote administration
- TP-Link AX3000 4-Stream Wi-Fi 6 Router
- Spectrum internet service

### Operating System

Installed Raspberry Pi OS 64-bit, based on Debian 13 (Trixie).

The Pi was configured with:
- Hostname: `<your_hostname>`
- Username: `<your_username>`
- SSH access for remote administration
- Wi-Fi network connectivity
- Time zone: `America/Los_Angeles`

The Raspberry Pi is managed from the Mac using Terminal and SSH.

---

## 2. Prepare the External Hard Drive

The Seagate 1 TB external hard drive was formatted as ext4 and mounted at:

`/mnt/pi_storage`

The drive's UUID is represented below as a placeholder:

`<your_drive_uuid>`

An entry was added to `/etc/fstab` to mount the drive automatically at startup:

```fstab
UUID=<your_drive_uuid> /mnt/pi_storage ext4 defaults,nofail 0 2
```

This allows the operating system to mount the external drive automatically whenever the Raspberry Pi starts.

---

## 3. Install Docker

Docker Engine was installed using the official Docker Debian repository for the Raspberry Pi's ARM64 architecture.

Docker Compose was installed as well.

The Docker installation was tested by running:

```bash
docker run hello-world
```

The Raspberry Pi user was added to the Docker group so Docker commands could be run without using `sudo`.

---

## 4. Move Docker Storage to the External Drive

Docker's default storage location is on the system drive. To preserve space on the 16 GB SD card, Docker storage was moved to the external hard drive.

Created the Docker storage directory:

```bash
sudo mkdir -p /mnt/pi_storage/docker/engine
```

Configured `/etc/docker/daemon.json`:

```json
{
  "data-root": "/mnt/pi_storage/docker/engine"
}
```

Docker was configured to require the external drive to be mounted before starting.

Created a systemd override using:

```bash
sudo systemctl edit docker
```

Added:

```ini
[Unit]
Requires=mnt-pi_storage.mount
After=mnt-pi_storage.mount
```

This ensures Docker starts after the external drive is mounted.

### Move containerd storage

Docker also uses containerd to manage container images and snapshots. Its storage was moved to the external drive as well.

The containerd configuration file is:

`/etc/containerd/config.toml`

The following setting was added:

```toml
root = "/mnt/pi_storage/docker/containerd"
```

The existing containerd configuration was backed up before editing.

A systemd override was created for containerd:

```ini
[Unit]
Requires=mnt-pi_storage.mount
After=mnt-pi_storage.mount
```

After reloading systemd and restarting the services, Docker and containerd were verified to use the external drive.

---

## 5. Create the Application Directories

Created the directories for Home Assistant, Pi-hole, and backups:

```bash
mkdir -p /mnt/pi_storage/docker/homeassistant/config

mkdir -p /mnt/pi_storage/docker/pihole/etc-pihole

mkdir -p /mnt/pi_storage/docker/pihole/etc-dnsmasq.d

mkdir -p /mnt/pi_storage/backups
```

The application directories were assigned to the Raspberry Pi user.

---

## 6. Install Home Assistant

Created the Home Assistant Docker Compose file:

`/mnt/pi_storage/docker/homeassistant/compose.yaml`

Configuration:

```yaml
services:
  homeassistant:
    container_name: homeassistant
    image: ghcr.io/home-assistant/home-assistant:stable
    network_mode: host
    environment:
      TZ: America/Los_Angeles
    volumes:
      - /mnt/pi_storage/docker/homeassistant/config:/config
      - /etc/localtime:/etc/localtime:ro
    restart: unless-stopped
```

### Start Home Assistant

From the Home Assistant directory:

```bash
cd /mnt/pi_storage/docker/homeassistant

docker compose up -d
```

Home Assistant runs using host networking, allowing it to communicate with devices on the local network.

Dashboard address:

`http://<pi_ip_address>:8123`

---

## 7. Install Pi-hole

Created the Pi-hole Docker Compose file:

`/mnt/pi_storage/docker/pihole/compose.yaml`

Configuration:

```yaml
services:
  pihole:
    container_name: pihole
    image: pihole/pihole:latest
    hostname: pihole
    network_mode: host
    environment:
      TZ: America/Los_Angeles
      FTLCONF_webserver_api_password: "YOUR_PIHOLE_PASSWORD"
      FTLCONF_dns_listeningMode: ALL
    volumes:
      - /mnt/pi_storage/docker/pihole/etc-pihole:/etc/pihole
      - /mnt/pi_storage/docker/pihole/etc-dnsmasq.d:/etc/dnsmasq.d
    restart: unless-stopped
```

The password value is replaced with a privately chosen password.

Host networking allows Pi-hole to use the Raspberry Pi's network interfaces directly. No Docker port mappings are required.

### Start Pi-hole

```bash
cd /mnt/pi_storage/docker/pihole

docker compose up -d
```

Pi-hole dashboard:

`http://<pi_ip_address>/admin`

Pi-hole is configured to listen for DNS requests on the host's network interfaces.

---

## 8. Verify Both Applications

Check running containers:

```bash
docker ps
```

Both `homeassistant` and `pihole` should appear in the running container list.

Check Docker's storage directory:

```bash
docker info --format '{{.DockerRootDir}}'
```

Expected result:

```text
/mnt/pi_storage/docker/engine
```

---

## 9. Test Pi-hole DNS

First, DNS was tested locally on the Raspberry Pi:

```bash
nslookup google.com 127.0.0.1
```

Then a known advertising domain was tested:

```bash
nslookup doubleclick.net 127.0.0.1
```

A blocking response of `0.0.0.0` confirmed that Pi-hole was filtering the domain.

---

## 10. Test DNS from the Mac

From the MacBook Air, Pi-hole was tested directly:

```bash
nslookup google.com <pi_ip_address>
```

The Mac successfully received a DNS response.

A blocking test was also performed:

```bash
nslookup doubleclick.net <pi_ip_address>
```

The expected blocking response was:

```text
Address: 0.0.0.0
```

---

## 11. Configure the Mac to Use Pi-hole

On macOS:

1. Open System Settings.
2. Select Wi-Fi.
3. Click Details next to the connected network.
4. Select DNS.
5. Add `<pi_ip_address>` as a DNS server.
6. Remove other DNS server entries for the test.
7. Save the settings.

Verified the configuration:

```bash
nslookup doubleclick.net
```

The DNS server reported by the command should be `<pi_ip_address>`.

---

## 12. Reserve the Raspberry Pi's IP Address

Logged into the TP-Link AX3000 router.

Under the router's Address Reservation settings, created a reservation for the Raspberry Pi using its MAC address.

Reserved address:

`<pi_ip_address>`

The reservation was enabled.

This keeps the Raspberry Pi's local IP address consistent, which is important because other devices rely on that address to reach Pi-hole.

---

## 13. Configure Router DNS

In the router's DHCP Server settings, configured:

| Setting | Value |
|---|---|
| Primary DNS | `<pi_ip_address>` |
| Secondary DNS | Left blank |

The router's DHCP server remains enabled.

This allows devices receiving network settings from the router to automatically use Pi-hole for DNS.

After saving, the configuration was tested from the Mac:

```bash
nslookup doubleclick.net
```

The Mac continued to report `<pi_ip_address>` as its DNS server, and Pi-hole returned `0.0.0.0` for the blocked domain.

---

## Final Configuration

The Raspberry Pi is now running:

- Docker Engine
- Docker Compose
- Home Assistant
- Pi-hole

Docker, containerd, and application data are stored on the external 1 TB hard drive.

The Raspberry Pi's IP address is reserved in the router, and the router distributes Pi-hole as its primary DNS server.

### Important Addresses

| Service | Address |
|---|---|
| Raspberry Pi | `<pi_ip_address>` |
| Home Assistant | `http://<pi_ip_address>:8123` |
| Pi-hole | `http://<pi_ip_address>/admin` |
| External Drive | `/mnt/pi_storage` |

### Future Improvements

- Integrate the Philips Hue Bridge with Home Assistant.
- Add a Zigbee USB coordinator.
- Configure automated backups.
- Consider moving the Raspberry Pi to a wired Ethernet connection for improved network reliability.
