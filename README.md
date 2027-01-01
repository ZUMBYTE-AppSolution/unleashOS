<p align="center"><img src="assets/brand/logo.svg" width="104" height="104" alt="unleashOS"></p>
<h1 align="center">unleashOS</h1>
<p align="center">Server-Betriebssystem für Speicher, Container, virtuelle Maschinen, Cloud und Firewall</p>
<p align="center"><b>Deutsch</b> · <a href="README.en.md">English</a></p>
<p align="center">
<a href="https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki">Wiki</a> ·
<a href="https://github.com/ZUMBYTE-AppSolution/unleashOS/releases">Releases</a> ·
<a href="CHANGELOG.md">Änderungen</a> ·
<a href="https://github.com/ZUMBYTE-AppSolution/unleashOS/issues">Ideen und Fehler</a>
</p>
<p align="center">
<img alt="Status: Beta 0.1.4" src="https://img.shields.io/badge/Status-Beta%200.1.4-7050b5?style=flat-square">
<img alt="Architektur: x86_64" src="https://img.shields.io/badge/Architektur-x86__64-29282e?style=flat-square">
<img alt="Start vom USB-Stick" src="https://img.shields.io/badge/Start-USB-29282e?style=flat-square">
<img alt="Updates: ghcr.io ohne Konto" src="https://img.shields.io/badge/Updates-ghcr.io%20ohne%20Konto-29282e?style=flat-square">
</p>

<picture>
<source media="(prefers-color-scheme: dark)" srcset="assets/brand/banner-dark.png">
<img alt="Übersicht von unleashOS mit Laufwerken, Prozessor, Arbeitsspeicher und Schutzstatus" src="assets/brand/banner-light.png">
</picture>

> [!IMPORTANT]
> **Version 0.1.4 ist eine Beta.** Sie ist in virtuellen Maschinen geprüft, auf echter Hardware noch nicht. Sichere wichtige Daten, bevor du Platten daran anschließt. Die Bilder zeigen die Oberfläche mit Demodaten.

## Umfang

| Bereich | Umfang |
|---|---|
| **Speicher** | Platten verschiedener Größe in einem Array, wahlweise ohne, mit einfacher oder doppelter Parität. SSD-Pools, Mover, SMART. Externe USB-Platten außerhalb des Arrays |
| **Dateidienste** | SMB, NFS und WebDAV mit gemeinsamen Benutzern und Rechten. SFTP, FTP und rsync sind geplant |
| **Docker** | Container und Compose verwalten, Vorlagen, Updates mit Rückfall, Docker Hub, GHCR und eigene Registries |
| **Virtuelle Maschinen** | KVM mit Vorlagen, CPU-Zuordnung, GPU- und USB-Durchreichung, Snapshots und Bildschirm im Browser |
| **Netzwerk** | Bonding, Bridges, VLANs, macvlan, ipvlan, NAT- und isolierte Netze, WireGuard |
| **Firewall** | Zonen, Regeln, Portweiterleitung, Sperrlisten, Angriffserkennung und Live-Protokoll |
| **Eigene Cloud** | Dateien, Links, Kalender, Kontakte und Fotos direkt auf deinen Freigaben |
| **unleashDNS** | Eigener Webserver und Reverse Proxy im Aufbau von NGINX: Lastverteilung, TCP/UDP-Streams, Zugriffslisten, Zertifikate und lokales DNS. Liest vorhandene NGINX-Konfigurationen |
| **Router** | Portfreigaben direkt anlegen: FRITZ!Box, UniFi, OPNsense, OpenWrt, MikroTik sowie UPnP und PCP |
| **API und Smarthome** | REST, MQTT, Prometheus und Webhooks mit eigenen API-Schlüsseln |
| **Support** | Tickets direkt aus der Oberfläche an Zumbyte senden, Antworten und Anhänge an derselben Stelle |
| **Plugins und Quellen** | Erweiterungen und App-Kataloge aus GitHub und anderen Repositories |

Die Oberfläche gibt es auf Deutsch und Englisch, hell und dunkel. Nicht benötigte Dienste lassen sich einzeln abschalten. Sie belegen dann weder Arbeitsspeicher noch Ports.

## Einblicke

### Speicher und Schutz

Fällt eine Platte aus, bleiben die Dateien erreichbar. Nach dem Tausch wird der Inhalt aus der Parität neu geschrieben.

![Speicher während der Rekonstruktion einer Platte](assets/screenshots/rekonstruktion.png)

### Container und virtuelle Maschinen

| Docker | VM erstellen |
|---|---|
| ![Liste der Docker-Container im dunklen Design](assets/screenshots/docker-dunkel.png) | ![Formular zum Erstellen einer virtuellen Maschine](assets/screenshots/vm-erstellen.png) |

### Netzwerk und Firewall

Netzwerk- und Firewalländerungen gelten sofort, werden aber ohne Bestätigung nach 30 Sekunden zurückgenommen. So sperrst du dich nicht aus.

| Netzwerkkarte | Firewall-Kontrollzentrum |
|---|---|
| ![Adapter, Bridges und virtuelle Netze als Karte](assets/screenshots/netzwerk.png) | ![Firewall mit Regeltest und blockierten Quellen](assets/screenshots/firewall-dunkel.png) |

| unleashDNS | Router |
|---|---|
| ![Hosts mit Zertifikaten in unleashDNS](assets/screenshots/unleashdns.png) | ![Portfreigaben im verbundenen Router](assets/screenshots/router.png) |

Wer lieber NGINX nutzt, schaltet unleashDNS ab und installiert NGINX als Docker-Container.

### Integrationen und Smarthome

| Dienste einzeln schalten | Werte im Smarthome |
|---|---|
| ![Integrationen mit Schaltern und Ports](assets/screenshots/integrationen.png) | ![Sensoren für Home Assistant](assets/screenshots/smarthome.png) |

### Konsole oder GUI

Beim Start wählst du zwischen Bash-Konsole und grafischer Oberfläche am Monitor. Im Netzwerk ist die Weboberfläche in beiden Fällen erreichbar.

| Startauswahl | Konsole |
|---|---|
| ![Startauswahl mit GUI, Konsole und abgesichertem Modus](assets/screenshots/startauswahl.png) | ![Konsole mit Serverstatus und Plattenliste](assets/screenshots/konsole.png) |

[Alle Bilder im Wiki ansehen](https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki/Einblicke)

## Umzug von Unraid

![Migrationsassistent mit erkannten Platten, Freigaben und Containern](assets/screenshots/migration.png)

**Zwei Wege:** über SSH auf einen neuen Server oder im selben Gerät durch Tausch des USB-Sticks.

Über SSH kommen mit: Container mit IP- und MAC-Adressen, Netze, App-Daten, NGINX Proxy Manager und SWAG, WireGuard, Freigaben und Benutzer mit SMB-Passwörtern, Skripte, SSH-Schlüssel und Passwörter. Das geht auch mit einem entfernten Root-Server.

Der Stickwechsel ist mit einem nachgestellten Unraid-Server geprüft: Ein Skript oder der Bootstick-Manager erstellt direkt auf Unraid den neuen Stick. Danach Server ausschalten, Stick tauschen, einschalten. Array und Pools, Adressen, Container, VMs, NGINX, WireGuard, Freigaben und Benutzer kommen ohne Kopieren mit, die Daten bleiben auf ihren Platten und der alte Stick unverändert. USB-Platten aus Unassigned Devices behalten Namen und Pfad. Erst wenn du den Testlauf bestätigst, gilt der Wechsel als endgültig. Der Test mit echter Hardware steht noch aus. [So läuft der Umzug](https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki/Umzug-von-Unraid).

**Lokale Docker-Images ab 0.1.3** – Lies Unraid mit dem Bootstick-Manager 0.3.4 neu ein und wähle eine Platte oder einen Pool für die Archive. Das hilft bei eigenen Images und Docker auf ZFS. Die TAR-Dateien sind unverschlüsselt und nur für root lesbar. Sichere App-Daten und Volumes getrennt.

**VMs mit Snapshots** – Fahre die VMs vor dem Einlesen herunter. Beim Stickwechsel kann die aktive QCOW2-Kette an ihrem Ort bleiben. Die Grundlagen müssen vollständig sein. Ältere Wiederherstellungspunkte verwaltest du weiterhin in Unraid. QEMU 11 unterstützt den Maschinentyp `pc-q35-10.2`.

## Bootstick-Manager

Die App für macOS und Windows schreibt unleashOS auf einen USB-Stick, verwaltet vorhandene Sticks und liest die Einstellungen eines Unraid-Servers über SSH ein.

| System | Download | SHA-256 |
|---|---|---|
| Windows 10 und 11, 64 Bit | [**ZIP, 0.3.4**](https://github.com/ZUMBYTE-AppSolution/unleashOS/releases/download/bootstick-v0.3.4/unleashOS-Bootstick-0.3.4-windows.zip) (8 MB) | `8848fa9ae1a08e78d70c0ad240b2b4aecca4a8b56137c7b3d63ad2d83865195b` |
| macOS ab 13, Apple und Intel | [**DMG, 0.3.4**](https://github.com/ZUMBYTE-AppSolution/unleashOS/releases/download/bootstick-v0.3.4/unleashOS-Bootstick-0.3.4-mac.dmg) (17 MB) | `a058ceecba9137b357b4543c2e886e92055339c7c9e56eee81e208703f2eec74` |

- **Ablauf:** Version laden, Stick wählen, schreiben. Beim Schreiben wird der Stick vollständig gelöscht.
- **ZFS:** Für Platten und Pools mit ZFS lädst du das ZFS-Paket mit einem eigenen Knopf dazu. OpenZFS steht unter der Lizenz CDDL.
- **Windows:** ZIP vollständig entpacken und `unleashOS-Bootstick.exe` starten.
- **macOS:** App in den Ordner „Programme“ ziehen und starten. Sie ist signiert und von Apple notarisiert.

## Installation und Updates

| Medium | Zweck | Status |
|---|---|---|
| USB-Image (`.img.gz`) | Dauerhaft vom USB-Stick starten oder von dort installieren | Beta |
| ISO (`.iso`) | Installation, VM, Fernwartung | Geplant |
| Updatepaket (`.ulu`) | Bestehendes System aktualisieren | Beta |
| ZFS-Paket (`.zfs.sfs`) | Zusatz für Server mit ZFS | Beta |

Updates lädt der Server aus dem öffentlichen Paket `ghcr.io/zumbyte-appsolution/unleashos`, ohne GitHub-Konto und ohne Token. Dieselben Dateien liegen zum Laden von Hand unter [Releases](https://github.com/ZUMBYTE-AppSolution/unleashOS/releases). Jede Datei wird mit ihrer Prüfsumme verglichen. Das neue System landet in einem zweiten Bereich; startet es nicht richtig, kehrt der Server zur vorherigen Version zurück.

## Status

| Bereich | Stand in 0.1.4 |
|---|---|
| Start vom Stick, Konsole, GUI, Installation, Updates mit Rückfall | Enthalten, in VMs geprüft |
| Array ohne, mit einfacher und doppelter Parität, Pools, Mover, externe Platten | Enthalten, in VMs geprüft |
| SMB, NFS, Cloud, Sicherungen | Enthalten |
| Docker, App-Store, virtuelle Maschinen | Enthalten |
| Netzwerk, Firewall, WireGuard, unleashDNS, Router | Enthalten |
| Umzug von Unraid über SSH und durch Stickwechsel | Enthalten, mit nachgestelltem Unraid geprüft |
| API, Smarthome, Plugins, Support | Enthalten |
| SFTP, FTP, rsync, USV, ISO, Secure Boot | Geplant |

Termine nennen wir erst, wenn sie belastbar sind.

## Häufige Fragen

<details><summary><b>Kann ich unleashOS schon ausprobieren?</b></summary><br>Ja, als Beta. Erstelle mit dem <a href="#bootstick-manager">Bootstick-Manager</a> einen Stick und starte einen Rechner davon. Nimm dafür zuerst ein Gerät ohne wichtige Daten.</details>

<details><summary><b>Ist der Quellcode öffentlich?</b></summary><br>Nein. Dieses Repository enthält Downloads, Dokumentation und Bilder. Die Open-Source-Pakete stammen unverändert aus Alpine Linux. Jedes Release nennt in einer Liste Version, Lizenz und den genauen Stand ihrer Quellen.</details>

<details><summary><b>Ist alles selbst entwickelt?</b></summary><br>Systemimage, Speicher-Engine, Verwaltung, Oberfläche, Cloud, unleashDNS, Firewall-Verwaltung und Migration entwickeln wir selbst. Als Fundament dienen bewährte Open-Source-Projekte wie Linux, KVM, Docker Engine und Samba.</details>

<details><summary><b>Gehört unleashOS zu Unraid?</b></summary><br>Nein. unleashOS ist ein unabhängiges Projekt von Zumbyte – AppSolution. Unraid ist eine Marke von Lime Technology, Inc. und wird hier nur genannt, um den Umzug zu beschreiben.</details>

## Mitreden

[Idee vorschlagen oder Fehler melden](https://github.com/ZUMBYTE-AppSolution/unleashOS/issues/new/choose) · [Sicherheitslücke vertraulich melden](SECURITY.md)

---

**Zumbyte – AppSolution · [www.zumbyte.de](https://www.zumbyte.de/)**
