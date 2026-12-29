<p align="center"><img src="assets/brand/logo.svg" width="104" height="104" alt="unleashOS"></p>
<h1 align="center">unleashOS</h1>
<p align="center">Server operating system for storage, containers, virtual machines, cloud and firewall</p>
<p align="center"><a href="README.md">Deutsch</a> · <b>English</b></p>

![Overview of unleashOS](assets/screenshots/overview-en.png)

> [!IMPORTANT]
> **The first beta, 0.1.0, is not out yet and is going through final testing.** The Boot Stick Manager is already available and lists the beta once it is released. Testing takes place in virtual machines, not on real hardware yet. The images show the interface with demo data.

## Boot Stick Manager

The app for macOS and Windows writes unleashOS to a USB stick, manages existing sticks and reads the settings of an Unraid server over SSH.

| System | Download | SHA-256 |
|---|---|---|
| Windows 10 and 11, 64-bit | [**ZIP, 0.3.0**](https://github.com/ZUMBYTE-AppSolution/unleashOS/raw/main/downloads/unleashOS-Bootstick-0.3.0-windows.zip) (8 MB) | `c679b37be23b3e95e4af90f59b07294ae95126ba30bbc419806185222635e566` |
| macOS 13 or later, Apple and Intel | [**DMG, 0.3.0**](https://github.com/ZUMBYTE-AppSolution/unleashOS/raw/main/downloads/unleashOS-Bootstick-0.3.0-mac.dmg) (17 MB) | `2beef2f8e32c5002b9f3c21e3f03f54d97b5b70a664c53349562418945552830` |

- **How it works:** download a version, choose a stick, write. Writing erases the whole stick.
- **ZFS:** for disks and pools with ZFS, download the ZFS package with its own button. OpenZFS is licensed under the CDDL.
- **Windows:** extract the whole ZIP and start `unleashOS-Bootstick.exe`.
- **macOS:** drag the app into the Applications folder and start it. It is signed and notarized by Apple.

## Features

| Area | Scope |
|---|---|
| **Storage** | Disks of different sizes in one array with no, single or double parity. SSD pools, mover, SMART. External USB disks outside the array |
| **File services** | SMB, NFS and WebDAV with shared users and permissions. SFTP, FTP and rsync are planned |
| **Docker** | Containers and Compose, templates, updates with fallback, custom registries |
| **Virtual machines** | KVM with CPU pinning, GPU and USB passthrough, snapshots, screen in the browser |
| **Network** | Bonding, bridges, VLANs, macvlan, ipvlan, NAT, WireGuard |
| **Firewall** | Zones, rules, port forwarding, blocklists, intrusion detection, live log |
| **unleashDNS** | Built-in web server and reverse proxy structured like NGINX: load balancing, TCP/UDP streams, access lists, certificates and local DNS. Reads existing NGINX configurations |
| **Router** | Creates port forwards on FRITZ!Box, UniFi, OPNsense, OpenWrt, MikroTik, or via UPnP and PCP |
| **Cloud** | Files, links, calendar, contacts and photos on your own shares |
| **API and smart home** | REST, MQTT, Prometheus and webhooks with dedicated API keys |
| **Support** | Send tickets to Zumbyte from the interface, with replies and attachments in the same place |
| **Unraid migration** | Over SSH to a new server (containers with IP and MAC, data, NGINX, WireGuard, shares and users with SMB passwords, scripts, credentials) or by swapping the USB stick. USB disks from Unassigned Devices keep their name and path |

Every service can be disabled. The interface is available in German and English, light and dark.

## Status

| Area | State in 0.1.0 |
|---|---|
| Boot from USB, console, GUI, installation, updates with fallback | Included, tested in VMs |
| Array with no, single and double parity, pools, mover, external disks | Included, tested in VMs |
| SMB, NFS, cloud, backups, Docker, app store, virtual machines | Included |
| Network, firewall, WireGuard, unleashDNS, router | Included |
| Unraid migration over SSH and by swapping the stick | Included, tested with a simulated Unraid server |
| API, smart home, plugins, support | Included |
| SFTP, FTP, rsync, UPS, ISO, Secure Boot | Planned |

The server downloads updates from the public package `ghcr.io/zumbyte-appsolution/unleashos`, without an account or token. From the beta on, the same files are available under [releases](https://github.com/ZUMBYTE-AppSolution/unleashOS/releases). Every file is compared with its checksum.

This repository contains downloads, documentation and images, no source code. The [wiki](https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki) is currently in German.

unleashOS is an independent project by Zumbyte – AppSolution. Unraid is a trademark of Lime Technology, Inc.

---

**Zumbyte – AppSolution · [www.zumbyte.de](https://www.zumbyte.de/)**
