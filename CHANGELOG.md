# Änderungen

## 0.1.7 Beta · 2. Januar 2027

- Im [Cluster](https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki/Cluster) kannst du einzelne gestoppte Container und VMs samt Daten und ausgewählten lokalen DNS-Einträgen umziehen. Die Quelle bleibt erhalten. Kopierte Proxy-Hosts sind zunächst deaktiviert.
- Ein erreichbarer Slave kann die Masterrolle samt Konten übernehmen. Melde dich anschließend neu an. Passkeys sind an die Domain gebunden. Halte Passwort und gegebenenfalls den TOTP-Code bereit.
- Bei einer [Neuinstallation](https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki/Installation#ersteinrichtung) kannst du die Rolle und das erste Konto ohne Konsolencode einrichten. Erledige das sofort an der lokalen grafischen Oberfläche oder direkt im vertrauenswürdigen privaten LAN. Externe Anfragen und Proxys sind gesperrt. Die Schutzmaßnahmen für vorhandene Konten, Umzug, Wiederherstellung und Slave-Kopplung bleiben bestehen.
- Unter [API → Endpunkte](https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki/API-und-Smarthome) kannst du die vollständigen URLs des ausgewählten Servers sowie Beispiele für curl und PowerShell kopieren. Die Liste zeigt das benötigte Recht je Endpunkt. `GET /api/public/v1` liefert die OpenAPI-Beschreibung. Für Serverdaten brauchst du weiterhin den vollständigen API-Schlüssel im Bearer-Header.
- Neu ausgestellte, selbst signierte Verwaltungszertifikate können die erkannten privaten LAN-Adressen enthalten. Vorhandene Zertifikate bleiben beim Update erhalten.
- Die Menüpunkte heißen jetzt [DNS](https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki/unleashDNS) und [VPN](https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki/UnleashVPN). Die Prozessübersicht und IKEv2 gibt es seit 0.1.6.
- [AutoDNS Refresh](https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki/unleashDNS#autodns-refresh) prüft die öffentliche IP für freigegebene A- oder AAAA-Einträge etwa alle fünf Minuten. Zur Auswahl stehen IONOS, Cloudflare, Hetzner Cloud, deSEC, DuckDNS, kompatible DynDNS2-Dienste und ein eigener HTTPS-Webhook. **IP prüfen** ändert keine DNS-Einträge. [English setup](https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki/unleashDNS#autodns-refresh-in-english).
- Unter **DNS → Konfiguration** kannst du natives NGINX mit Formularen oder einer vollständigen `nginx.conf` einschalten. Ohne Umstellung bleibt der integrierte Webserver aktiv. NGINX prüft die Konfiguration mit `nginx -t`. Die installierten Module bestimmen, welche Direktiven verfügbar sind.
- **Vor dem Wechsel auf 0.1.6 oder älter** die Konfiguration und eingebundene Dateien sichern. Wähle als Webserver wieder **DNS**. Prüfe und übernimm die gespeicherten Formulare. Teste danach die Zugriffslisten. Änderungen im Freitext werden nicht in die Formulare übertragen.

## Bootstick-Manager 0.3.5 · 2. Januar 2027

- Die Desktop-App sucht beim Öffnen nach Manager-Updates. Bei der Versionsnummer kannst du die Prüfung erneut starten. Für den Wechsel von älteren Versionen [installiere 0.3.5 einmal von Hand](https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki/Installation#bootstick-manager-aktualisieren).
- Der Download beginnt nach deiner Zustimmung. Der Manager prüft Manifest-Signatur, SHA-256 und Programmsignatur und startet nach dem Austausch neu. Während einer laufenden Aufgabe ist das Update gesperrt. Die Serverinstallation bleibt unverändert.
- Beim [Umzug von Unraid](https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki/Umzug-von-Unraid) nennen die Hinweise zu NGINX die betroffene Anweisung und, soweit verfügbar, Datei und Zeile im Quellcontainer. Bei nicht übertragbaren Schutzregeln bleiben betroffene Hosts oder Streams ausgeschaltet.
- Lies Unraid mit der neuen Version erneut ein. Vergleiche Anmeldung, Zugriffslisten und TLS-Prüfung mit dem Original. Die Bezeichnungen **DNS** und **VPN** entsprechen der Weboberfläche.

## 0.1.6 Beta · 2. Januar 2027

- Die Übersicht zeigt Prozesse des ausgewählten Servers mit Threads und Status. Suche nach Name oder PID und sortiere nach CPU-Anteil, RAM, Name oder PID. Die Gesamtansicht im Cluster zeigt Prozesszahlen und verfügbare Sensoren.
- Die Server-API und Prometheus melden die Auslastung einzelner Kerne, Swap, Temperaturen und Prozesszahlen. Für `GET /api/public/v1/processes` benötigen API-Schlüssel das eigene Leserecht für Prozesse. Aufrufparameter und Umgebungsvariablen bleiben privat.
- [UnleashVPN](https://github.com/ZUMBYTE-AppSolution/unleashOS/wiki/UnleashVPN) unterstützt IKEv2 mit einem eigenen Zertifikat pro Gerät. Apple-Profile und Windows-Pakete lassen sich im Heimnetz per Einmal-QR abrufen. Der Code gilt höchstens fünf Minuten. Das Profilpasswort wird getrennt übermittelt.
- Bestehende WireGuard-Zugänge bleiben erhalten. Für das System-VPN richtest du je Gerät ein neues Profil ein. Prüfe den Zugang von außerhalb des Heimnetzes, bevor du den alten Tunnel deaktivierst.
- Belegt ein DNS-Dienst einer VM-Brücke bereits Port 53, kann unleashDNS auf der privaten IPv4-Adresse des Servers lauschen. Explizite Bindungen und Zugriffslisten bleiben unverändert.

## 0.1.5 Beta · 1. Januar 2027

- Unter **System → Cluster** siehst du die Ressourcen aller Server oder verwaltest einen einzelnen Server. Du kannst Container und VMs direkt auf einem Slave anlegen. Der Cluster hat einen aktiven Master und kein automatisches Failover
- Slaves behalten ihre eigene Weboberfläche. Beitritt und Anmeldung bestätigst du mit deinem Masterkonto und dem achtstelligen Code des Slaves. Das Cluster-VPN ist optional
- Das grafische GRUB-Menü zeigt Version und Startarten. Beim Start vom USB-Stick öffnet `g` die grafische Oberfläche und `s` den abgesicherten Modus. Das A/B-Update lässt den bisherigen Bootloader unverändert
- Das Installer-ISO für x86_64 und ARM64 richtet unleashOS auf einem leeren Systemlaufwerk ein. Nach dem Neustart wählst du die Serverrolle im Browser
- UnleashVPN übernimmt bestehende WireGuard-Zugänge. Für Geräte mit passendem privatem Schlüssel kannst du einen QR-Code oder eine Konfigurationsdatei erzeugen
- Der Umzugsassistent zeigt die erkannten NGINX-Ziele und Ports. Sind VMs oder Container nur im LAN erreichbar, führt die Anleitung durch DNS, Portweiterleitung, Proxy und Zielserver

## Bootstick-Manager 0.3.4 · 1. Januar 2027

- Beim Erstellen eines Sticks kannst du Single, Master oder Slave vorgeben oder die Wahl bis zum ersten Start offenlassen. Für einen Slave kannst du die Einladung am Master reservieren
- Über **ISO herunterladen** speicherst du ein geprüftes Installationsabbild ohne USB-Stick
- Beim Einlesen von Unraid siehst du die erkannten Proxy-Ports, mögliche Konflikte und die vorhandenen WireGuard-Profile

## 0.1.4 Beta · 31. Dezember 2026

- VMs mit externen QCOW2-Snapshots behalten die aktive Datei und ihre Grundlagen. Beim Stickwechsel entfällt das Zusammenführen auf Unraid. Vor der Übernahme prüft unleashOS die Kette erneut
- Alpine Linux 3.24 mit QEMU 11 unterstützt den Maschinentyp `pc-q35-10.2`. Bei fehlenden Versionen bevorzugt unleashOS einen festen Typ derselben Familie. Den Hinweis zur Windows-Aktivierung erhalten nur Windows-Gäste
- Für den Umzug mit Snapshots die VM ausschalten und mit dem neuen Manager ein frisches Paket erstellen

## Bootstick-Manager 0.3.3 · 31. Dezember 2026

- Beim Einlesen werden absolute und relative Verweise der aktiven Snapshot-Kette erfasst. Hinweise zeigen, ob die Grundlagen vollständig sind
- Die Verwaltung alter Wiederherstellungspunkte und alternative Zweige bleiben auf Unraid

## 0.1.3 Beta · 31. Dezember 2026

- Beim ersten Start prüft und lädt unleashOS die lokal abgelegten Docker-Images anhand ihrer Prüfsummen und Image-IDs. Bei einem fehlenden oder beschädigten Archiv bleibt der betroffene Container aus
- Umzugspakete im Format 1 bleiben lesbar. Für lokale Image-Archive ist ein neues Paket im Format 2 erforderlich

## Bootstick-Manager 0.3.2 · 31. Dezember 2026

- Beim Stickwechsel lässt sich eine Platte oder ein Pool für Docker-Images auswählen. Die Archive bleiben auf dem Server, auch bei einer Verbindung über SSH
- Das verschlüsselte Umzugspaket enthält die Zuordnung mit Pfaden, Größen und Prüfsummen. Die TAR-Dateien selbst sind unverschlüsselt und nur für root lesbar

## 0.1.2 Beta · 30. Dezember 2026

- Platten in USB-Gehäusen werden als Teil von Array und Pools wiedererkannt. unleashOS liest ihre Kennung jetzt wie Unraid von der Platte im Gehäuse
- Online-Updates werden ab dieser Version nur noch mit gültiger Unterschrift angenommen

## Bootstick-Manager 0.3.1 · 30. Dezember 2026

- Das Umzugspaket nimmt den Schlüssel verschlüsselter Platten mit, wenn Unraid ihn noch kennt
- Verschlüsselte USB-Platten aus Unassigned Devices kommen beim Umzug mit
- Versionen aus dem Netz werden nur noch mit gültiger Unterschrift geladen, also ab 0.1.1

## 0.1.1 Beta · 30. Dezember 2026

Verschlüsselte Platten mit LUKS, demselben Verfahren wie bei Unraid.

- Array, Pools und externe Platten, die Unraid verschlüsselt hat, laufen mit ihrem Passwort oder ihrer Schlüsseldatei weiter, auch ZFS auf LUKS
- Beim Umzug kommt der Schlüssel im verschlüsselten Umzugspaket mit. Fehlt er dort, fragt unleashOS danach
- Neue Platten, Pools und Partitionen lassen sich verschlüsseln, das Passwort von Array und Pools lässt sich ändern
- Nach dem Hochfahren wartet der Speicher auf das Passwort. Auf Wunsch merkt es sich der Server

In virtuellen Maschinen geprüft, auf echter Hardware noch nicht.

## 0.1.0 Beta · 30. Dezember 2026

Erste Veröffentlichung.

- Start vom USB-Stick mit Konsole oder GUI, Installation auf eine Platte, Partitionsmanager
- Array mit bis zu zwei Paritätsplatten, Pools, Mover, externe USB-Platten unter `/mnt/disks`
- Freigaben über SMB und NFS, eigene Cloud, verschlüsselte Sicherungen
- Docker mit App-Store, virtuelle Maschinen, Netzwerk, Firewall, WireGuard, unleashDNS
- Umzug von Unraid über SSH oder durch Stickwechsel, mit Testlauf und Rückweg. USB-Platten aus Unassigned Devices kommen mit
- ZFS als eigenes Paket, das der Bootstick-Manager auf Knopfdruck lädt
- Updates ohne Konto und ohne Token von ghcr.io, mit Rückfall auf die vorherige Version

In virtuellen Maschinen geprüft, auf echter Hardware noch nicht.

## Konzept · 26. Dezember 2026

- Systemplan für Speicher, Container, VMs, Netzwerk und Firewall
- Klickbares Mockup mit Demodaten in Hell und Dunkel
- Startauswahl für Konsole und GUI, Installer
- Umzug von Unraid über SSH, läuft in der Entwicklungsumgebung: Container mit IP und MAC, Netze, Daten, NGINX, WireGuard, Freigaben, Benutzer mit SMB-Passwörtern, Skripte, SSH-Schlüssel und Passwörter
- Freigaben über SMB mit Benutzern und Rechten laufen in der Entwicklungsumgebung
- Freigaben über NFS (NFSv4, auf Wunsch NFSv3) mit Regeln je Gerät laufen in der Entwicklungsumgebung, auch die Übernahme der Regeln von Unraid
- Docker, App-Store, WireGuard und eigene Skripte laufen in der Entwicklungsumgebung mit echten Diensten
- unleashDNS: eigener Webserver und Reverse Proxy im Aufbau von NGINX, mit lokalem DNS und Import. Der Dienst läuft in der Entwicklungsumgebung und nimmt echte Anfragen an
- Router-Anbindung für Portfreigaben, zum Beispiel FRITZ!Box
- Deutsch und Englisch
- Eigene Cloud mit Portal, Dateimanager, Kalender, Kontakten, Fotos und Übernahme aus Nextcloud läuft in der Entwicklungsumgebung
- Verschlüsselte Sicherungen von Ordnern, Containern, virtuellen Maschinen und Einstellungen laufen in der Entwicklungsumgebung
- Plugins laufen signiert und abgeschottet in der Entwicklungsumgebung
- Abschaltbare Integrationen, geplant sind außerdem SFTP, FTP/FTPS und rsync
- Support-Tickets an Zumbyte direkt aus der Oberfläche
- API mit eigenen Schlüsseln, MQTT, Prometheus und Webhooks läuft in der Entwicklungsumgebung
