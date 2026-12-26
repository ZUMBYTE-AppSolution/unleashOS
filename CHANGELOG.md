# Änderungen

## Konzept · 26. Dezember 2026

- Systemplan für Speicher, Container, VMs, Netzwerk und Firewall
- Klickbares Mockup mit Demodaten in Hell und Dunkel
- Startauswahl für Konsole und GUI, Installer
- Umzug von Unraid über SSH, läuft in der Entwicklungsumgebung: Container mit IP und MAC, Netze, Daten, NGINX, WireGuard, Freigaben, Benutzer mit SMB-Passwörtern, Skripte, SSH-Schlüssel und Passwörter
- Freigaben über SMB mit Benutzern und Rechten laufen in der Entwicklungsumgebung
- Docker, App-Store, WireGuard und eigene Skripte laufen in der Entwicklungsumgebung mit echten Diensten
- unleashDNS: eigener Webserver und Reverse Proxy im Aufbau von NGINX, mit lokalem DNS und Import. Der Dienst läuft in der Entwicklungsumgebung und nimmt echte Anfragen an
- Router-Anbindung für Portfreigaben, zum Beispiel FRITZ!Box
- Deutsch und Englisch
- Eigene Cloud mit Portal, Dateimanager, Kalender, Kontakten, Fotos und Übernahme aus Nextcloud läuft in der Entwicklungsumgebung
- Verschlüsselte Sicherungen von Ordnern, Containern, virtuellen Maschinen und Einstellungen laufen in der Entwicklungsumgebung
- Plugins laufen signiert und abgeschottet in der Entwicklungsumgebung
- Abschaltbare Integrationen, geplant sind außerdem NFS, SFTP, FTP/FTPS und rsync
- Support-Tickets an Zumbyte direkt aus der Oberfläche
- API mit eigenen Schlüsseln, MQTT, Prometheus und Webhooks läuft in der Entwicklungsumgebung

Es gibt noch kein installierbares Image.
