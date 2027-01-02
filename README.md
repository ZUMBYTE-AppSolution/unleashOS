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
<img alt="Status: Beta 0.1.7" src="https://img.shields.io/badge/Status-Beta%200.1.7-7050b5?style=flat-square">
<img alt="Architektur: x86_64 und ARM64" src="https://img.shields.io/badge/Architektur-x86__64%20%2F%20ARM64-29282e?style=flat-square">
<img alt="Start vom USB-Stick" src="https://img.shields.io/badge/Start-USB-29282e?style=flat-square">
<img alt="Updates: ghcr.io ohne Konto" src="https://img.shields.io/badge/Updates-ghcr.io%20ohne%20Konto-29282e?style=flat-square">
</p>

<picture>
<source media="(prefers-color-scheme: dark)" srcset="assets/brand/banner-dark.png">
<img alt="Übersicht von unleashOS mit Laufwerken, Prozessor, Arbeitsspeicher und Schutzstatus" src="assets/brand/banner-light.png">
</picture>

> [!IMPORTANT]
> **Version 0.1.7 ist eine Beta.** Probiere sie zuerst auf einem Testserver aus. Sichere wichtige Daten, bevor du Platten daran anschließt. Die Bilder zeigen die Oberfläche mit Demodaten.

## Neu in 0.1.7

- Unter **API → Endpunkte** kannst du die vollständigen URLs des gewählten Servers kopieren. Die [Anleitung](https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki/API-und-Smarthome) zeigt die erste Abfrage und erklärt Fehler 401 und 403. Die Basis-URL liefert die OpenAPI-Beschreibung. Für Messwerte sendest du den vollständigen Schlüssel im Header `Authorization: Bearer <API-Schlüssel>`.
- Die Menüpunkte heißen jetzt **DNS** und **VPN**. Unter [DNS → Konfiguration](https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki/unleashDNS) kannst du natives NGINX mit Formularen oder einer vollständigen `nginx.conf` aktivieren. Der integrierte Webserver bleibt die Vorgabe. **Vor einem Downgrade auf 0.1.6 oder älter** wieder **DNS** als Webserver wählen, die Konfiguration prüfen und übernehmen. Teste danach die Zugriffslisten.
- Unter [DNS → AutoDNS Refresh](https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki/unleashDNS#autodns-refresh) kannst du einzelne öffentliche A- und AAAA-Einträge bei einem IP-Wechsel aktualisieren lassen. **IP prüfen** fragt nur die Adresse ab. Die automatische Aktualisierung gibst du für jeden Eintrag einzeln frei.
- Der [Bootstick-Manager 0.3.5](https://github.com/ZUMBYTE-AppSolution/unleashOS/releases/tag/bootstick-v0.3.5) zeigt beim Unraid-Umzug, welche NGINX-Anweisungen du in der Quelldatei prüfen musst. Bei nicht übertragbaren Schutzregeln bleiben betroffene Hosts oder Streams ausgeschaltet.

## Seit 0.1.6

- Unter **Übersicht** siehst du die Prozesse des ausgewählten Servers. Suche nach Name oder PID und sortiere nach CPU, RAM, Name oder PID. Die Sensorliste zeigt die vom System erkannten Temperaturen.
- Die [Server-API](https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki/API-und-Smarthome) meldet die Last pro Kern, Swap und Prozesszahlen. Für Prozessnamen und PIDs brauchst du das eigene Leserecht **Prozesse**.
- [VPN](https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki/UnleashVPN) unterstützt IKEv2 für iPhone, iPad, Mac und Windows. Der Einmal-QR im Heimnetz gilt höchstens fünf Minuten. Das Profilpasswort übermittelst du separat. WireGuard-Zugänge bleiben erhalten.

## Cluster und ISO-Installation

[unleashOS 0.1.7 Beta](https://github.com/ZUMBYTE-AppSolution/unleashOS/releases/tag/v0.1.7) · [ISO x86_64](https://github.com/ZUMBYTE-AppSolution/unleashOS/releases/download/v0.1.7/unleashOS-0.1.7-x86_64.iso) · [ISO ARM64](https://github.com/ZUMBYTE-AppSolution/unleashOS/releases/download/v0.1.7/unleashOS-0.1.7-aarch64.iso)

- **Single** läuft eigenständig. Auf einem **Master** öffnest du **System → Cluster → Server hinzufügen** und erstellst für jeden **Slave** eine Einladung. Gib auf dem Slave die Master-Adresse und das Token ein. Der Slave verbindet sich über TCP 7443. Bestätige den angezeigten achtstelligen Code am Master und vergib dann einen Servernamen. Die Weboberfläche des Slaves bleibt verfügbar.
- In der **Gesamtansicht** siehst du Status und Ressourcen aller Server. Wähle **Verwalten** für einen einzelnen Server oder lege eine VM oder einen Container direkt auf dem Zielserver an. Das Cluster-VPN ist optional. Der Cluster arbeitet mit einem aktiven Master und bietet kein automatisches Failover.
- Unter **Ressourcen → Umziehen** kopierst du eine gestoppte VM oder einen Container mit optionalen DNS- und Proxy-Einträgen. Die Quelle bleibt als Rückfallkopie erhalten. Prüfe das Ziel und starte nur dort den Dienst.
- Unter **Server → Master wechseln** übergibst du die Verwaltung an einen Slave. Alle Mitglieder müssen online sein. [Voraussetzungen, DNS-Auswahl und Masterwechsel](https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki/Cluster).
- Für einen entfernten Server lädst du das passende ISO oben oder über **ISO herunterladen** im Bootstick-Manager. Binde die Datei als virtuelle DVD ein und starte davon. Wähle ein leeres Systemlaufwerk und richte das Netzwerk ein. **Die Bestätigung löscht das gewählte Laufwerk.** Entferne die ISO nach der Installation und wähle nach dem Neustart deine Serverrolle im Browser.

**Neuinstallation ab 0.1.7** – Wähle sofort die Rolle und lege bei **Single** oder **Master** das erste Konto an. Dafür brauchst du keinen Einrichtungscode von der Konsole. Nutze die lokale grafische Oberfläche oder greife direkt aus einem vertrauenswürdigen privaten LAN zu, an das der Server angeschlossen ist. Externe Zugriffe und Anfragen über Proxys sind für die Ersteinrichtung gesperrt.

Bei einer öffentlichen IP nutze die lokale Oberfläche über die Konsole deines Anbieters oder ein direkt angeschlossenes privates Verwaltungsnetz. Ein vorhandenes Root-Passwort, die Unraid-Übernahme und die Wiederherstellung bleiben geschützt. Für die Slave-Kopplung brauchst du weiterhin das Einladungstoken und die Bestätigung am Master.

Öffne die Verwaltung im LAN unter `https://<Server-IP>:7444`. Vergleiche den SHA-256-Fingerabdruck des selbst signierten Zertifikats mit der Anzeige auf der Serverkonsole.

## Umfang

| Bereich | Umfang |
|---|---|
| **Speicher** | Platten verschiedener Größe in einem Array, wahlweise ohne, mit einfacher oder doppelter Parität. SSD-Pools, Mover, SMART. Externe USB-Platten außerhalb des Arrays |
| **Dateidienste** | SMB, NFS und WebDAV mit gemeinsamen Benutzern und Rechten. SFTP, FTP und rsync sind geplant |
| **Docker** | Container und Compose verwalten, Vorlagen, Updates mit Rückfall, Docker Hub, GHCR und eigene Registries |
| **Virtuelle Maschinen** | KVM mit Vorlagen, CPU-Zuordnung, GPU- und USB-Durchreichung, Snapshots und Bildschirm im Browser |
| **Netzwerk** | Bonding, Bridges, VLANs, macvlan, ipvlan, NAT- und isolierte Netze, VPN mit IKEv2 und WireGuard |
| **Firewall** | Zonen, Regeln, Portweiterleitung, Sperrlisten, Angriffserkennung und Live-Protokoll |
| **Eigene Cloud** | Dateien, Links, Kalender, Kontakte und Fotos direkt auf deinen Freigaben |
| **DNS** | Integrierter Webserver oder natives NGINX, Reverse Proxy, Lastverteilung, TCP/UDP-Streams, Zugriffslisten, Zertifikate und lokales DNS |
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

| DNS | Router |
|---|---|
| ![Hosts mit Zertifikaten in DNS](assets/screenshots/unleashdns.png) | ![Portfreigaben im verbundenen Router](assets/screenshots/router.png) |

Wer NGINX als Docker-Container nutzt, schaltet den integrierten Dienst unter **DNS** ab.

### Integrationen und Smarthome

| Dienste einzeln schalten | Werte im Smarthome |
|---|---|
| ![Integrationen mit Schaltern und Ports](assets/screenshots/integrationen.png) | ![Sensoren für Home Assistant](assets/screenshots/smarthome.png) |

### Konsole oder GUI

Im grafischen GRUB-Menü wählst du die Startart. Beim Start vom USB-Stick öffnet `g` die grafische Oberfläche und `s` den abgesicherten Modus. Die Bash-Konsole kannst du im Menü wählen. Im Netzwerk ist die Weboberfläche in beiden Fällen erreichbar.

Das neue Startmenü ist auf frisch erstellten Sticks und bei einer Neuinstallation per ISO enthalten. Ein A/B-Update mit einer `.ulu`-Datei lässt den vorhandenen Bootloader unverändert.

| Startauswahl | Konsole |
|---|---|
| ![Startauswahl mit GUI, Konsole und abgesichertem Modus](assets/screenshots/startauswahl.png) | ![Konsole mit Serverstatus und Plattenliste](assets/screenshots/konsole.png) |

[Alle Bilder im Wiki ansehen](https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki/Einblicke)

## Umzug von Unraid

![Migrationsassistent mit erkannten Platten, Freigaben und Containern](assets/screenshots/migration.png)

**Zwei Wege:** über SSH auf einen neuen Server oder im selben Gerät durch Tausch des USB-Sticks.

Über SSH kommen mit: Container mit IP- und MAC-Adressen, Netze, App-Daten, NGINX Proxy Manager und SWAG, WireGuard, Freigaben und Benutzer mit SMB-Passwörtern, Skripte, SSH-Schlüssel und Passwörter. Das geht auch mit einem entfernten Root-Server.

Der Stickwechsel ist mit einem nachgestellten Unraid-Server geprüft: Ein Skript oder der Bootstick-Manager erstellt direkt auf Unraid den neuen Stick. Danach Server ausschalten, Stick tauschen, einschalten. Array und Pools, Adressen, Container, VMs, NGINX, WireGuard, Freigaben und Benutzer kommen ohne Kopieren mit, die Daten bleiben auf ihren Platten und der alte Stick unverändert. USB-Platten aus Unassigned Devices behalten Namen und Pfad. Erst wenn du den Testlauf bestätigst, gilt der Wechsel als endgültig. Der Test mit echter Hardware steht noch aus. [So läuft der Umzug](https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki/Umzug-von-Unraid).

**Webzugriff und VPN** – Der Manager zeigt erkannte NGINX-Ziele und Ports. Ist eine VM oder ein Container nur im LAN erreichbar, prüfe mithilfe der Anleitung im Umzugsassistenten DNS, Portweiterleitung und Reverse Proxy. Unter **VPN** kannst du vorhandene WireGuard-Profile übernehmen und QR-Codes erstellen, wenn der Geräteschlüssel vorliegt.

**Lokale Docker-Images ab 0.1.3** – Lies Unraid mit dem Bootstick-Manager 0.3.5 neu ein und wähle eine Platte oder einen Pool für die Archive. Das hilft bei eigenen Images und Docker auf ZFS. Die TAR-Dateien sind unverschlüsselt und nur für root lesbar. Sichere App-Daten und Volumes getrennt.

**VMs mit Snapshots** – Fahre die VMs vor dem Einlesen herunter. Beim Stickwechsel kann die aktive QCOW2-Kette an ihrem Ort bleiben. Die Grundlagen müssen vollständig sein. Ältere Wiederherstellungspunkte verwaltest du weiterhin in Unraid. QEMU 11 unterstützt den Maschinentyp `pc-q35-10.2`.

## Bootstick-Manager

Die App für macOS und Windows lädt Installations-ISOs herunter, schreibt unleashOS auf einen USB-Stick, verwaltet vorhandene Sticks und liest die Einstellungen eines Unraid-Servers über SSH ein.

| System | Download | SHA-256 |
|---|---|---|
| Windows 10 und 11, 64 Bit | [**ZIP, 0.3.5**](https://github.com/ZUMBYTE-AppSolution/unleashOS/releases/download/bootstick-v0.3.5/unleashOS-Bootstick-0.3.5-windows.zip) | [SHA-256](https://github.com/ZUMBYTE-AppSolution/unleashOS/releases/download/bootstick-v0.3.5/unleashOS-Bootstick-0.3.5-windows.zip.sha256) |
| macOS ab 13, Apple und Intel | [**DMG, 0.3.5**](https://github.com/ZUMBYTE-AppSolution/unleashOS/releases/download/bootstick-v0.3.5/unleashOS-Bootstick-0.3.5-mac.dmg) | [SHA-256](https://github.com/ZUMBYTE-AppSolution/unleashOS/releases/download/bootstick-v0.3.5/unleashOS-Bootstick-0.3.5-mac.dmg.sha256) |

- **Ablauf:** Version laden, Stick wählen, schreiben. Beim Schreiben wird der Stick vollständig gelöscht.
- **ZFS:** Für Platten und Pools mit ZFS lädst du das ZFS-Paket mit einem eigenen Knopf dazu. OpenZFS steht unter der Lizenz CDDL.
- **Windows** – Entpacke die ZIP vollständig in einen beschreibbaren Ordner und starte `unleashOS-Bootstick.exe`.
- **macOS** – Kopiere die signierte, von Apple notarisierte App aus dem DMG nach „Programme“ und starte sie dort.

### Den Manager aktualisieren

Wenn du noch eine ältere Version hast, installiere **0.3.5 einmal von Hand** über den Download oben. Ab dieser Version sucht die Desktop-App beim Öffnen nach Updates. Für eine manuelle Prüfung klicke unten bei der Manager-Version auf **Update prüfen**.

Warte, bis alle Aufgaben abgeschlossen sind. Klicke auf die angezeigte neue Version und bestätige **Herunterladen und installieren**. Der Manager prüft das signierte Manifest, die SHA-256-Prüfsumme und die Programmsignatur, ersetzt sich und startet neu. USB-Sticks und laufende unleashOS-Server bleiben unverändert.

## Installation und Updates

| Medium | Zweck | Status |
|---|---|---|
| USB-Image (`.img.gz`) | Dauerhaft vom USB-Stick starten oder von dort installieren | Beta |
| ISO (`.iso`) | Installation auf einem leeren Systemlaufwerk, auch über eine virtuelle DVD | Beta |
| Updatepaket (`.ulu`) | Bestehendes System aktualisieren | Beta |
| ZFS-Paket (`.zfs.sfs`) | Zusatz für Server mit ZFS | Beta |

Der Server bezieht freigegebene Updates aus dem öffentlichen Paket `ghcr.io/zumbyte-appsolution/unleashos`, ohne GitHub-Konto und ohne Token. Die Installationsdateien und Updatepakete findest du auch unter [Releases](https://github.com/ZUMBYTE-AppSolution/unleashOS/releases). Jede Datei wird mit ihrer Prüfsumme verglichen. Das neue System landet in einem zweiten Bereich. Bei einem fehlgeschlagenen Start kehrt der Server zur vorherigen Version zurück.

## Status

| Bereich | Stand in 0.1.7 |
|---|---|
| Start vom Stick, Konsole, GUI, Installation, Updates mit Rückfall | Enthalten, in VMs geprüft |
| Array ohne, mit einfacher und doppelter Parität, Pools, Mover, externe Platten | Enthalten, in VMs geprüft |
| SMB, NFS, Cloud, Sicherungen | Enthalten |
| Docker, App-Store, virtuelle Maschinen | Enthalten |
| Netzwerk, Firewall, VPN, DNS, Router | Enthalten |
| Umzug von Unraid über SSH und durch Stickwechsel | Enthalten, mit nachgestelltem Unraid geprüft |
| API, Smarthome, Plugins, Support | Enthalten |
| ISO-Installation und Cluster mit einem aktiven Master | Beta |
| SFTP, FTP, rsync, USV, Secure Boot | Geplant |

Termine nennen wir erst, wenn sie belastbar sind.

## Häufige Fragen

<details><summary><b>Kann ich unleashOS schon ausprobieren?</b></summary><br>Ja, als Beta. Erstelle mit dem <a href="#bootstick-manager">Bootstick-Manager</a> einen Stick und starte einen Rechner davon. Nimm dafür zuerst ein Gerät ohne wichtige Daten.</details>

<details><summary><b>Ist der Quellcode öffentlich?</b></summary><br>Nein. Dieses Repository enthält Downloads, Dokumentation und Bilder. Die Open-Source-Pakete stammen unverändert aus Alpine Linux. Jedes Release nennt in einer Liste Version, Lizenz und den genauen Stand ihrer Quellen.</details>

<details><summary><b>Ist alles selbst entwickelt?</b></summary><br>Systemimage, Speicher-Engine, Verwaltung, Oberfläche, Cloud, DNS, Firewall-Verwaltung und Migration entwickeln wir selbst. Als Fundament dienen bewährte Open-Source-Projekte wie Linux, KVM, Docker Engine und Samba.</details>

<details><summary><b>Gehört unleashOS zu Unraid?</b></summary><br>Nein. unleashOS ist ein unabhängiges Projekt von Zumbyte – AppSolution. Unraid ist eine Marke von Lime Technology, Inc. und wird hier nur genannt, um den Umzug zu beschreiben.</details>

## Mitreden

[Idee vorschlagen oder Fehler melden](https://github.com/ZUMBYTE-AppSolution/unleashOS/issues/new/choose) · [Sicherheitslücke vertraulich melden](SECURITY.md)

---

**Zumbyte – AppSolution · [www.zumbyte.de](https://www.zumbyte.de/)**
