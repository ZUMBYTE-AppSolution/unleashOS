<p align="center"><img src="assets/brand/logo.svg" width="104" height="104" alt="unleashOS"></p>
<h1 align="center">unleashOS</h1>
<p align="center">Server operating system for storage, containers, virtual machines, cloud and firewall</p>
<p align="center"><a href="README.md">Deutsch</a> · <b>English</b></p>

![Overview of unleashOS](assets/screenshots/overview-en.png)

> [!IMPORTANT]
> **Version 0.1.4 is a beta.** It has been tested in virtual machines, not on real hardware yet. Back up important data before connecting disks. The images show the interface with demo data.

**Local Docker images since 0.1.3** – Read the Unraid configuration again with Boot Stick Manager 0.3.3 and select a disk or pool for the archives. This is especially useful for custom images and Docker on ZFS. The TAR files are unencrypted and readable only by root. Back up app data and volumes separately.

**VMs with snapshots** – Shut down the VMs before scanning. When swapping sticks, the active QCOW2 chain can stay in place with all its backing files. Existing restore points are still managed on Unraid. QEMU 11 supports `pc-q35-10.2`.

## Boot Stick Manager

The app for macOS and Windows writes unleashOS to a USB stick, manages existing sticks and reads the settings of an Unraid server over SSH.

| System | Download | SHA-256 |
|---|---|---|
| Windows 10 and 11, 64-bit | [**ZIP, 0.3.3**](https://github.com/ZUMBYTE-AppSolution/unleashOS/releases/download/bootstick-v0.3.3/unleashOS-Bootstick-0.3.3-windows.zip) (8 MB) | `f48295b7e10ff66d93dcb463d79ecbd3c7f61b673ff1aa0fdc72aeb49f6c9b15` |
| macOS 13 or later, Apple and Intel | [**DMG, 0.3.3**](https://github.com/ZUMBYTE-AppSolution/unleashOS/releases/download/bootstick-v0.3.3/unleashOS-Bootstick-0.3.3-mac.dmg) (17 MB) | `457ac648c87d7fa7f3290c7bfaf6af1beaf83b80769540f2910658d4472dfaec` |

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

| Area | State in 0.1.4 |
|---|---|
| Boot from USB, console, GUI, installation, updates with fallback | Included, tested in VMs |
| Array with no, single and double parity, pools, mover, external disks | Included, tested in VMs |
| SMB, NFS, cloud, backups, Docker, app store, virtual machines | Included |
| Network, firewall, WireGuard, unleashDNS, router | Included |
| Unraid migration over SSH and by swapping the stick | Included, tested with a simulated Unraid server |
| API, smart home, plugins, support | Included |
| SFTP, FTP, rsync, UPS, ISO, Secure Boot | Planned |

The server downloads updates from the public package `ghcr.io/zumbyte-appsolution/unleashos`, without an account or token. The same files are available under [releases](https://github.com/ZUMBYTE-AppSolution/unleashOS/releases). Every file is compared with its checksum.

This repository contains downloads, documentation and images, no source code. The [wiki](https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki) is currently in German.

unleashOS is an independent project by Zumbyte – AppSolution. Unraid is a trademark of Lime Technology, Inc.

---

**Zumbyte – AppSolution · [www.zumbyte.de](https://www.zumbyte.de/)**
