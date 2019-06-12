Diese Anleitung funktioniert nur, wenn Elexis-OOB einmal initialisiert wurde, wie hier gezeigt: <https://elexis.ch/oob/doc/#!config.md>

Um ein Dumpfile (backup.sql) in die OOB Datenbank einzulesen, gehen Sie so vor:

* Dumpfile in den Docker-container kopieren: `docker cp elexis-dump.sql elx_elexisdb:/opt/`

* Ein Terminal im Container öffnen: `docker exec -it elx_elexisdb /bin/bash`

Die restlichen Befehle werden dann innerhalb des Containers abgesetzt. Wir loggen uns in den mysql-Server ein, erstellen die Datenbank neu und befallen sie aus dem Dumpfile. Danach verlassen wir mysql, löschen das Dumpfile und verlassen den Container:

    mysql -u root -pelexisadmin
    drop database elexisoob
    create database elexisoob
    use elexisoob;
    source /opt/elexis-dump.sql
    exit
    rm /opt/elexis-dump.sql
    exit
