<p align="center"><img src="assets/brand/logo.svg" width="104" height="104" alt="unleashOS"></p>
<h1 align="center">unleashOS</h1>
<p align="center">Server operating system for storage, containers, virtual machines, cloud and firewall</p>
<p align="center"><a href="README.md">Deutsch</a> · <b>English</b></p>

![Overview of unleashOS](assets/screenshots/overview-en.png)

> [!IMPORTANT]
> **Version 0.1.7 is a beta.** Start with a test server. Back up important data before connecting disks. The images show the interface with demo data.

## New in 0.1.7

- Copy full URLs for the selected server under **API → Endpoints**. The [API guide](https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki/API-und-Smarthome#server-monitoring-in-english) covers your first request and errors 401 and 403. The base URL returns the OpenAPI schema. For metrics, send the full key in the `Authorization: Bearer <API key>` header.
- The menu entries are now **DNS** and **VPN**. Under [DNS → Configuration](https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki/unleashDNS#native-nginx-in-english), you can enable native NGINX with forms or a full `nginx.conf`. The built-in web server remains the default. **Before downgrading to 0.1.6 or earlier**, select **DNS** as the web server again, test and apply the configuration, then verify access lists.
- Under [DNS → AutoDNS Refresh](https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki/unleashDNS#autodns-refresh-in-english), you can update individual public A and AAAA records when your IP changes. **Check IP** only looks up the address. Enable automatic updates separately for each record.
- [Boot Stick Manager 0.3.5](https://github.com/ZUMBYTE-AppSolution/unleashOS/releases/tag/bootstick-v0.3.5) flags NGINX directives to review in the original configuration when migrating from Unraid. Affected hosts or streams stay disabled when the importer cannot preserve their access controls.

## Since 0.1.6

- The **Overview** lists processes on the selected server. Search by name or PID and sort by CPU, RAM, name or PID. Temperatures come from sensors the operating system detects.
- The [server API](https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki/API-und-Smarthome) reports per-core usage, swap and process counts. Process names and PIDs require the separate **Processes** read permission.
- [VPN](https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki/UnleashVPN#native-ikev2-on-apple-devices-and-windows) supports IKEv2 for iPhone, iPad, Mac and Windows. One-time QR codes expire within five minutes and only work on the LAN. Send the profile password separately. Existing WireGuard connections are preserved.

## Clusters and ISO installation

[unleashOS 0.1.7 Beta](https://github.com/ZUMBYTE-AppSolution/unleashOS/releases/tag/v0.1.7) · [ISO x86_64](https://github.com/ZUMBYTE-AppSolution/unleashOS/releases/download/v0.1.7/unleashOS-0.1.7-x86_64.iso) · [ISO ARM64](https://github.com/ZUMBYTE-AppSolution/unleashOS/releases/download/v0.1.7/unleashOS-0.1.7-aarch64.iso)

- **Single** runs independently. On a **Master**, open **System → Cluster → Add server** and create an invitation for each **Slave**. Enter the master address and token on the slave. The slave connects over TCP 7443. Approve its eight-digit code on the master, then name the server. Each slave keeps its own web interface.
- **Overview** shows the status and resources of all servers. Select **Manage** to work on a single server or choose a destination when creating a VM or container. The cluster VPN is optional. This release has one active master and no automatic failover.
- Under **Resources → Move**, copy one stopped VM or container with optional DNS and proxy entries. The source remains available as a fallback. Check the target and start the service there only.
- Under **Server → Change master**, transfer management to a slave while all members are online. [Requirements, DNS selection and master handoff](https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki/Cluster#english).
- For a remote server, use the matching ISO above or choose **Download ISO** in Boot Stick Manager. Mount the file as a virtual DVD and boot from it. Select a blank system drive and configure networking. **Confirming erases the selected drive.** Eject the ISO and restart, then choose the server role in your browser.

**Fresh installations starting with 0.1.7** – Choose the role immediately. For **Single** or **Master**, create the first account right away. No console setup code is required. Use the local graphical interface or connect directly from a trusted private LAN attached to the server. Initial setup blocks external and proxied requests.

If the server has a public IP address, use the local interface through your provider’s console or a directly connected private management network. Existing root passwords, Unraid migration and recovery remain protected. Pairing a slave still requires an invitation token and approval on the master.

On the LAN, open the admin interface at `https://<server-IP>:7444`. Compare the SHA-256 fingerprint of the self-signed certificate with the one displayed on the server console.

On newly written USB drives, the graphical GRUB menu lets you press `g` for the local web interface or `s` for safe mode. The menu also ships with fresh ISO installations. An A/B update using a `.ulu` file leaves the existing bootloader unchanged.

**Migrating from Unraid** – Check the NGINX destinations and ports detected by the manager. If a VM or container is only reachable on the LAN, follow the migration guide to check DNS, port forwarding and the reverse proxy. Under **VPN**, you can import existing WireGuard profiles and generate QR codes when the device key is available.

**Local Docker images since 0.1.3** – Read the Unraid configuration again with Boot Stick Manager 0.3.5 and select a disk or pool for the archives. This is especially useful for custom images and Docker on ZFS. The TAR files are unencrypted and readable only by root. Back up app data and volumes separately.

**VMs with snapshots** – Shut down the VMs before scanning. When swapping sticks, the active QCOW2 chain can stay in place with all its backing files. Existing restore points are still managed on Unraid. QEMU 11 supports `pc-q35-10.2`.

## Boot Stick Manager

The app for macOS and Windows downloads installer ISOs, writes unleashOS to a USB stick, manages existing sticks and reads the settings of an Unraid server over SSH.

| System | Download | SHA-256 |
|---|---|---|
| Windows 10 and 11, 64-bit | [**ZIP, 0.3.5**](https://github.com/ZUMBYTE-AppSolution/unleashOS/releases/download/bootstick-v0.3.5/unleashOS-Bootstick-0.3.5-windows.zip) | [SHA-256](https://github.com/ZUMBYTE-AppSolution/unleashOS/releases/download/bootstick-v0.3.5/unleashOS-Bootstick-0.3.5-windows.zip.sha256) |
| macOS 13 or later, Apple and Intel | [**DMG, 0.3.5**](https://github.com/ZUMBYTE-AppSolution/unleashOS/releases/download/bootstick-v0.3.5/unleashOS-Bootstick-0.3.5-mac.dmg) | [SHA-256](https://github.com/ZUMBYTE-AppSolution/unleashOS/releases/download/bootstick-v0.3.5/unleashOS-Bootstick-0.3.5-mac.dmg.sha256) |

- **How it works:** download a version, choose a stick, write. Writing erases the whole stick.
- **ZFS:** for disks and pools with ZFS, download the ZFS package with its own button. OpenZFS is licensed under the CDDL.
- **Windows** – Extract the complete ZIP to a writable folder and run `unleashOS-Bootstick.exe`.
- **macOS** – Copy the signed, Apple-notarized app from the DMG to Applications and open it there.

### Updating the manager

If you use an older version, **install 0.3.5 manually once** using the download above. Starting with this version, the desktop app checks for updates when it opens. To check manually, select **Check for updates** next to the manager version.

Wait for all tasks to finish. Select the new version and confirm **Download and install**. The manager verifies the signed manifest, SHA-256 checksum and platform code signature, replaces itself and restarts. USB drives and running unleashOS servers remain unchanged.

## Features

| Area | Scope |
|---|---|
| **Storage** | Disks of different sizes in one array with no, single or double parity. SSD pools, mover, SMART. External USB disks outside the array |
| **File services** | SMB, NFS and WebDAV with shared users and permissions. SFTP, FTP and rsync are planned |
| **Docker** | Containers and Compose, templates, updates with fallback, custom registries |
| **Virtual machines** | KVM with CPU pinning, GPU and USB passthrough, snapshots, screen in the browser |
| **Network** | Bonding, bridges, VLANs, macvlan, ipvlan, NAT, VPN with IKEv2 and WireGuard |
| **Firewall** | Zones, rules, port forwarding, blocklists, intrusion detection, live log |
| **DNS** | Built-in web server or native NGINX, reverse proxy, load balancing, TCP/UDP streams, access lists, certificates and local DNS |
| **Router** | Creates port forwards on FRITZ!Box, UniFi, OPNsense, OpenWrt, MikroTik, or via UPnP and PCP |
| **Cloud** | Files, links, calendar, contacts and photos on your own shares |
| **API and smart home** | REST, MQTT, Prometheus and webhooks with dedicated API keys |
| **Support** | Send tickets to Zumbyte from the interface, with replies and attachments in the same place |
| **Unraid migration** | Over SSH to a new server (containers with IP and MAC, data, NGINX, WireGuard, shares and users with SMB passwords, scripts, credentials) or by swapping the USB stick. USB disks from Unassigned Devices keep their name and path |

Every service can be disabled. The interface is available in German and English, light and dark.

## Status

| Area | State in 0.1.7 |
|---|---|
| Boot from USB, console, GUI, installation, updates with fallback | Included, tested in VMs |
| Array with no, single and double parity, pools, mover, external disks | Included, tested in VMs |
| SMB, NFS, cloud, backups, Docker, app store, virtual machines | Included |
| Network, firewall, VPN, DNS, router | Included |
| Unraid migration over SSH and by swapping the stick | Included, tested with a simulated Unraid server |
| API, smart home, plugins, support | Included |
| ISO installation and clusters with one active master | Beta |
| SFTP, FTP, rsync, UPS, Secure Boot | Planned |

The server downloads updates from the public package `ghcr.io/zumbyte-appsolution/unleashos`, without an account or token. The same files are available under [releases](https://github.com/ZUMBYTE-AppSolution/unleashOS/releases). Every file is compared with its checksum.

This repository contains downloads, documentation and images, no source code. The [wiki](https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki) is currently in German.

unleashOS is an independent project by Zumbyte – AppSolution. Unraid is a trademark of Lime Technology, Inc.

---

**Zumbyte – AppSolution · [www.zumbyte.de](https://www.zumbyte.de/)**
