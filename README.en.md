<p align="center"><img src="assets/brand/logo.svg" width="104" height="104" alt="unleashOS"></p>
<h1 align="center">unleashOS</h1>
<p align="center">Server operating system for storage, containers, virtual machines, cloud and firewall</p>
<p align="center"><a href="README.md">Deutsch</a> · <b>English</b></p>

![Overview of unleashOS](assets/screenshots/overview-en.png)

> [!IMPORTANT]
> **unleashOS itself cannot be downloaded yet.** It is in the concept phase. All images show a clickable mockup with demo data, not a running system. The features below are planned. An early test version of the [Boot Stick Manager](#boot-stick-manager) is available.

## Boot Stick Manager

The app for macOS and Windows writes unleashOS to a USB stick, manages existing sticks and reads the settings of an Unraid server over SSH.

| System | Download | SHA-256 |
|---|---|---|
| Windows 10 and 11, 64-bit | [**ZIP, 0.2.0**](https://github.com/ZUMBYTE-AppSolution/unleashOS/raw/main/downloads/unleashOS-Bootstick-0.2.0-windows.zip) (5 MB) | `95de5221b7974ab279c85696c9bee62ec8924d6057e31ae9875a7f5ac2538f1d` |
| macOS 13 or later, Apple and Intel | [**DMG, 0.2.0**](https://github.com/ZUMBYTE-AppSolution/unleashOS/raw/main/downloads/unleashOS-Bootstick-0.2.0-mac.dmg) (10 MB) | `e74d61b07bec4625f2da80193e44051ce6b71e22d3b0a09c0504c3859f1999a5` |

- **Early test version:** there is no boot image yet. Until then the app only accepts images on your computer. It has not been tried with real USB sticks or a real Unraid server yet. Writing erases the whole stick.
- **Windows:** extract the whole ZIP and start `unleashOS-Bootstick.exe`.
- **macOS:** drag the app into the Applications folder. It is signed but not yet notarized by Apple, so macOS blocks the first start. Then click **Open Anyway** in **System Settings → Privacy & Security**.

## Planned features

| Area | Scope |
|---|---|
| **Storage** | Disks of different sizes in one array with no, single or double parity. SSD pools, mover, SMART |
| **File services** | SMB, NFS, SFTP, FTP/FTPS, WebDAV and rsync with shared users and permissions |
| **Docker** | Containers and Compose, templates, updates with fallback, custom registries |
| **Virtual machines** | KVM with CPU pinning, GPU and USB passthrough, snapshots, screen in the browser |
| **Network** | Bonding, bridges, VLANs, macvlan, ipvlan, NAT, WireGuard |
| **Firewall** | Zones, rules, port forwarding, blocklists, intrusion detection, live log |
| **unleashDNS** | Built-in web server and reverse proxy structured like NGINX: load balancing, TCP/UDP streams, access lists, certificates and local DNS. Reads existing NGINX configurations |
| **Router** | Creates port forwards on FRITZ!Box, UniFi, OPNsense, OpenWrt, MikroTik, or via UPnP and PCP |
| **Cloud** | Files, links, calendar, contacts and photos on your own shares |
| **API and smart home** | REST, MQTT, Prometheus and webhooks with dedicated API keys |
| **Support** | Send tickets to Zumbyte from the interface, with replies and attachments in the same place |
| **Unraid migration** | Over SSH to a new server (works in development: containers with IP and MAC, data, NGINX, WireGuard, shares and users with SMB passwords, scripts, credentials) or by swapping the USB stick (planned) |

Every service can be disabled. The interface is available in German and English, light and dark.

## Status

| Version | Content | State |
|---|---|---|
| Concept | System plan and clickable mockup | ✅ Done |
| 0.1 | Boot from USB and ISO, console, GUI, parity prototype | ⏳ Next |
| 0.2 – 0.8 | Array, shares, Docker, VMs, network, plugins, cloud, migration | Planned |
| 0.9 | Public beta | Planned |
| 1.0 | First stable release | Planned |

Pre-releases up to 0.8 are for test data only. Updates will come from the public [releases](https://github.com/ZUMBYTE-AppSolution/unleashOS/releases), without an account or API key.

This repository contains downloads, documentation and images, no source code. The [wiki](https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki) is currently in German.

unleashOS is an independent project by Zumbyte – AppSolution. Unraid is a trademark of Lime Technology, Inc.

---

**Zumbyte – AppSolution · [www.zumbyte.de](https://www.zumbyte.de/)**
