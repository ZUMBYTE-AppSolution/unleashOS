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
<img alt="Status: Konzept" src="https://img.shields.io/badge/Status-Konzept-7050b5?style=flat-square">
<img alt="Architektur: x86_64" src="https://img.shields.io/badge/Architektur-x86__64-29282e?style=flat-square">
<img alt="Start von USB und ISO geplant" src="https://img.shields.io/badge/Start-USB%20%C2%B7%20ISO%20(geplant)-29282e?style=flat-square">
<img alt="Updates: GitHub Releases" src="https://img.shields.io/badge/Updates-GitHub%20Releases%20(geplant)-29282e?style=flat-square">
</p>

<picture>
<source media="(prefers-color-scheme: dark)" srcset="assets/brand/banner-dark.png">
<img alt="Übersicht von unleashOS mit Laufwerken, Prozessor, Arbeitsspeicher und Schutzstatus" src="assets/brand/banner-light.png">
</picture>

> [!IMPORTANT]
> **unleashOS selbst gibt es noch nicht zum Herunterladen.** Es ist in der Konzeptphase. Alle Bilder zeigen ein klickbares Mockup mit Demodaten, kein laufendes System. Die Funktionen auf dieser Seite sind geplant und entstehen Schritt für Schritt. Vorab gibt es eine frühe Testversion des [Bootstick-Managers](#bootstick-manager).

## Was unleashOS können wird

| Bereich | Umfang |
|---|---|
| **Speicher** | Platten verschiedener Größe in einem Array, wahlweise ohne, mit einfacher oder doppelter Parität. SSD-Pools, Mover, SMART |
| **Dateidienste** | SMB, NFS, SFTP, FTP/FTPS, WebDAV und rsync mit gemeinsamen Benutzern und Rechten |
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

Der Umzug über SSH läuft in der Entwicklungsumgebung: Container mit IP- und MAC-Adressen, Netze, App-Daten, NGINX Proxy Manager und SWAG, WireGuard, Freigaben und Benutzer mit SMB-Passwörtern, Skripte, SSH-Schlüssel und Passwörter. Das geht auch mit einem entfernten Root-Server. Der Stickwechsel ist geplant. Dafür liest der Assistent den alten USB-Stick oder ein Flash-Backup ein und übernimmt auch Plattenzuordnung, Freigaben, Benutzer, VMs und Netzwerk. Er arbeitet zuerst nur lesend, macht einen Testlauf und verändert den alten Stick nicht. [So ist der Umzug geplant](https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki/Umzug-von-Unraid).

## Bootstick-Manager

Die App für macOS und Windows schreibt unleashOS auf einen USB-Stick, verwaltet vorhandene Sticks und liest die Einstellungen eines Unraid-Servers über SSH ein.

| System | Download | SHA-256 |
|---|---|---|
| Windows 10 und 11, 64 Bit | [**ZIP, 0.2.0**](https://github.com/ZUMBYTE-AppSolution/unleashOS/raw/main/downloads/unleashOS-Bootstick-0.2.0-windows.zip) (5 MB) | `95de5221b7974ab279c85696c9bee62ec8924d6057e31ae9875a7f5ac2538f1d` |
| macOS ab 13, Apple und Intel | [**DMG, 0.2.0**](https://github.com/ZUMBYTE-AppSolution/unleashOS/raw/main/downloads/unleashOS-Bootstick-0.2.0-mac.dmg) (10 MB) | `e74d61b07bec4625f2da80193e44051ce6b71e22d3b0a09c0504c3859f1999a5` |

- **Frühe Testversion:** Ein Boot-Image gibt es noch nicht. Die App nimmt bis dahin nur Abbilder an, die auf deinem Rechner liegen. Mit echten USB-Sticks und einem echten Unraid-Server ist sie noch nicht erprobt. Beim Schreiben wird der Stick vollständig gelöscht.
- **Windows:** ZIP vollständig entpacken und `unleashOS-Bootstick.exe` starten.
- **macOS:** App in den Ordner „Programme“ ziehen. Sie ist signiert, aber noch nicht von Apple notarisiert. Beim ersten Start blockiert macOS sie deshalb. Danach unter **Systemeinstellungen → Datenschutz & Sicherheit** auf **Dennoch öffnen** klicken.

## Installation und Updates

| Medium | Zweck | Status |
|---|---|---|
| USB-Image (`.img.gz`) | Dauerhaft vom USB-Stick starten | Geplant für 0.1 |
| ISO (`.iso`) | Installation, VM, Fernwartung | Geplant für 0.1 |
| Updatepaket (`.ulu`) | Bestehendes System aktualisieren | Geplant für 0.1 |

Updates kommen aus den öffentlichen [Releases](https://github.com/ZUMBYTE-AppSolution/unleashOS/releases). Dafür sind weder GitHub-Konto noch API-Schlüssel nötig. Jedes Paket wird signiert. Das neue System landet in einem zweiten Bereich; startet es nicht richtig, kehrt der Server zur vorherigen Version zurück.

## Status

| Version | Inhalt | Stand |
|---|---|---|
| Konzept | Systemplan und klickbares Mockup | ✅ Fertig |
| 0.1 | Start von USB und ISO, Konsole, GUI, Prototyp der Parität | ⏳ Als Nächstes |
| 0.2 | Array ohne, mit einfacher und doppelter Parität | Geplant |
| 0.3 | Pools, Freigaben, Mover, alle Dateidienste | Geplant |
| 0.4 | Docker, App-Store, Container-Updates | Geplant |
| 0.5 | Virtuelle Maschinen | Geplant |
| 0.6 | Netzwerk, Firewall, VPN, unleashDNS, Router-Anbindung | Geplant |
| 0.7 | Plugins, API, Smarthome, Sicherungen, USV | Geplant |
| 0.8 | Eigene Cloud, Umzug von Unraid | Geplant |
| 0.9 | Öffentliche Beta | Geplant |
| 1.0 | Erste stabile Ausgabe | Geplant |

Termine nennen wir erst, wenn sie belastbar sind. Bis einschließlich 0.8 sind Vorabversionen nur für Testdaten gedacht.

## Häufige Fragen

<details><summary><b>Kann ich unleashOS schon ausprobieren?</b></summary><br>Noch nicht. Den <a href="#bootstick-manager">Bootstick-Manager</a> gibt es als frühe Testversion. Über „Watch“ → „Custom“ → „Releases“ benachrichtigt dich GitHub, sobald die erste Version erscheint.</details>

<details><summary><b>Ist der Quellcode öffentlich?</b></summary><br>Nein. Dieses Repository enthält Downloads, Dokumentation und Bilder. Quellcode von enthaltenen Open-Source-Komponenten stellen wir mit jedem Release bereit, soweit deren Lizenzen das verlangen.</details>

<details><summary><b>Ist alles selbst entwickelt?</b></summary><br>Systemimage, Speicher-Engine, Verwaltung, Oberfläche, Cloud, unleashDNS, Firewall-Verwaltung und Migration entwickeln wir selbst. Als Fundament dienen bewährte Open-Source-Projekte wie Linux, KVM, Docker Engine und Samba.</details>

<details><summary><b>Gehört unleashOS zu Unraid?</b></summary><br>Nein. unleashOS ist ein unabhängiges Projekt von Zumbyte – AppSolution. Unraid ist eine Marke von Lime Technology, Inc. und wird hier nur genannt, um den Umzug zu beschreiben.</details>

## Mitreden

[Idee vorschlagen oder Fehler melden](https://github.com/ZUMBYTE-AppSolution/unleashOS/issues/new/choose) · [Sicherheitslücke vertraulich melden](SECURITY.md)

---

**Zumbyte – AppSolution · [www.zumbyte.de](https://www.zumbyte.de/)**
