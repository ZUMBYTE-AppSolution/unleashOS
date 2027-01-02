<p align="center"><img src="assets/brand/logo.svg" width="104" height="104" alt="unleashOS"></p>
<h1 align="center">unleashOS</h1>
<p align="center">Server operating system for storage, containers, virtual machines, cloud and firewall</p>
<p align="center"><a href="README.md">Deutsch</a> · <b>English</b></p>

![Overview of unleashOS](assets/screenshots/overview-en.png)

> [!IMPORTANT]
> **Version 0.1.6 is a beta.** The release has been tested in virtual machines. Back up important data before connecting disks. The images show the interface with demo data.

## New in 0.1.6

- The **Overview** lists processes on the selected server. Search by name or PID and sort by CPU, RAM, name or PID. Temperatures come from sensors the operating system detects.
- The [server API](https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki/API-und-Smarthome) reports per-core usage, swap and process counts. Process names and PIDs require the separate **Processes** read permission.
- [UnleashVPN](https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki/UnleashVPN) adds IKEv2 for iPhone, iPad, Mac and Windows. One-time QR codes expire within five minutes and only work on the LAN. Send the profile password separately. Existing WireGuard connections are preserved.

## Clusters and ISO installation

[unleashOS 0.1.6 Beta](https://github.com/ZUMBYTE-AppSolution/unleashOS/releases/tag/v0.1.6) · [ISO x86_64](https://github.com/ZUMBYTE-AppSolution/unleashOS/releases/download/v0.1.6/unleashOS-0.1.6-x86_64.iso) · [ISO ARM64](https://github.com/ZUMBYTE-AppSolution/unleashOS/releases/download/v0.1.6/unleashOS-0.1.6-aarch64.iso)

- **Single** runs independently. On a **Master**, open **System → Cluster → Add server** and create an invitation for each **Slave**. Enter the master address and token on the slave. The slave connects over TCP 7443. Approve its eight-digit code on the master, then name the server. Each slave keeps its own web interface.
- **Overview** shows the status and resources of all servers. Select **Manage** to work on a single server or choose a destination when creating a VM or container. The cluster VPN is optional. This release has one active master and no automatic failover.
- For a remote server, use the matching ISO above or choose **Download ISO** in Boot Stick Manager. Mount the file as a virtual DVD and boot from it. Select a blank system drive and configure networking. **Confirming erases the selected drive.** Eject the ISO and restart, then choose the server role in your browser.

Open the admin interface on a trusted network at `https://<server-IP>:7444`. Compare the SHA-256 fingerprint of the self-signed certificate with the one displayed on the server console.

On newly written USB drives, the graphical GRUB menu lets you press `g` for the local web interface or `s` for safe mode. The menu also ships with fresh ISO installations. An A/B update using a `.ulu` file leaves the existing bootloader unchanged.

**Migrating from Unraid** – Check the NGINX destinations and ports detected by the manager. If a VM or container is only reachable on the LAN, follow the migration guide to check DNS, port forwarding and the reverse proxy. UnleashVPN imports existing WireGuard profiles and provides QR codes when the device key is available.

**Local Docker images since 0.1.3** – Read the Unraid configuration again with Boot Stick Manager 0.3.4 and select a disk or pool for the archives. This is especially useful for custom images and Docker on ZFS. The TAR files are unencrypted and readable only by root. Back up app data and volumes separately.

**VMs with snapshots** – Shut down the VMs before scanning. When swapping sticks, the active QCOW2 chain can stay in place with all its backing files. Existing restore points are still managed on Unraid. QEMU 11 supports `pc-q35-10.2`.

## Boot Stick Manager

The app for macOS and Windows downloads installer ISOs, writes unleashOS to a USB stick, manages existing sticks and reads the settings of an Unraid server over SSH.

| System | Download | SHA-256 |
|---|---|---|
| Windows 10 and 11, 64-bit | [**ZIP, 0.3.4**](https://github.com/ZUMBYTE-AppSolution/unleashOS/releases/download/bootstick-v0.3.4/unleashOS-Bootstick-0.3.4-windows.zip) (8 MB) | `8848fa9ae1a08e78d70c0ad240b2b4aecca4a8b56137c7b3d63ad2d83865195b` |
| macOS 13 or later, Apple and Intel | [**DMG, 0.3.4**](https://github.com/ZUMBYTE-AppSolution/unleashOS/releases/download/bootstick-v0.3.4/unleashOS-Bootstick-0.3.4-mac.dmg) (17 MB) | `a058ceecba9137b357b4543c2e886e92055339c7c9e56eee81e208703f2eec74` |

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
| **Network** | Bonding, bridges, VLANs, macvlan, ipvlan, NAT, UnleashVPN with IKEv2 and WireGuard |
| **Firewall** | Zones, rules, port forwarding, blocklists, intrusion detection, live log |
| **unleashDNS** | Built-in web server and reverse proxy structured like NGINX: load balancing, TCP/UDP streams, access lists, certificates and local DNS. Reads existing NGINX configurations |
| **Router** | Creates port forwards on FRITZ!Box, UniFi, OPNsense, OpenWrt, MikroTik, or via UPnP and PCP |
| **Cloud** | Files, links, calendar, contacts and photos on your own shares |
| **API and smart home** | REST, MQTT, Prometheus and webhooks with dedicated API keys |
| **Support** | Send tickets to Zumbyte from the interface, with replies and attachments in the same place |
| **Unraid migration** | Over SSH to a new server (containers with IP and MAC, data, NGINX, WireGuard, shares and users with SMB passwords, scripts, credentials) or by swapping the USB stick. USB disks from Unassigned Devices keep their name and path |

Every service can be disabled. The interface is available in German and English, light and dark.

## Status

| Area | State in 0.1.6 |
|---|---|
| Boot from USB, console, GUI, installation, updates with fallback | Included, tested in VMs |
| Array with no, single and double parity, pools, mover, external disks | Included, tested in VMs |
| SMB, NFS, cloud, backups, Docker, app store, virtual machines | Included |
| Network, firewall, UnleashVPN, unleashDNS, router | Included |
| Unraid migration over SSH and by swapping the stick | Included, tested with a simulated Unraid server |
| API, smart home, plugins, support | Included |
| ISO installation and clusters with one active master | Beta |
| SFTP, FTP, rsync, UPS, Secure Boot | Planned |

The server downloads updates from the public package `ghcr.io/zumbyte-appsolution/unleashos`, without an account or token. The same files are available under [releases](https://github.com/ZUMBYTE-AppSolution/unleashOS/releases). Every file is compared with its checksum.

This repository contains downloads, documentation and images, no source code. The [wiki](https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki) is currently in German.

unleashOS is an independent project by Zumbyte – AppSolution. Unraid is a trademark of Lime Technology, Inc.

---

**Zumbyte – AppSolution · [www.zumbyte.de](https://www.zumbyte.de/)**
