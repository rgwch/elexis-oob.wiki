Wegen der einfacheren Wartbarkeit empfehle ich, serverseitig nur noch Elexis-OOB zu verwenden.

Um eine existierende Elexis-Installation auf Elexis-OOB upzugraden, empfiehlt sich folgendes Vorgehen (Anleitung funktioniert nur für eine MySQL basierte existierende Installation):

1. [[Backup der Datenbank]] und falls vorhanden des Dokumentenverzeichnisses 
2. Installation Elexis-OOB [Kurzanleitung](https://github.com/rgwch/elexis-oob), [Ausführlich](https://elexis.ch/oob/doc/#!install.md)
3. [[Einlesen des Datenbank-Backups in OOB]]
4. [[Anpassen des Lucinda-Verzeichnisses aufs existierende Dokumenten-Verzeichnis.]]

Nach diesen Schritten können Sie Elexis-OOB mit `docker-compose stop` und `docker-compose up -d` neu starten. Wenn Sie sonst nichts am Setup geändert haben, müssen Sie Ihren Clients nun beibringen, dass die Verbindung auf Port 3312 anstatt 3306 erfolgen soll. 