Standardmässig richtet elexis-oob das Dokumentenmanagement-System so ein, dass sowohl Dokumente, als auch Index in speziellen "Volumes" namens lucindadata und lucindabase abgelegt wereden. Daran ist an sich nichts falsch, aber manchmal möchte man zumindest die Dokumente lieber in einem Verzeichnis, auf das man auch mit anderen Programmen zugreifen kann, zum Beispiel um Dokumente vom Scanner direkt dort hin zu schicken. Das geht so:

erstellen Sie ein Unterverzeichnis in Ihrem elexis-oob Verzeichnis, zum Beispiel namens "local".
Kopieren Sie die Datei .env in dieses Verzeichnis
Ändern Sie den Eintrag `LUCINDA_DOCS=lucindadata` so, dass er auf das gewünschte Verzeichnis zeigt. Hier muss der volle absolute Pfad angegeben werden, also etwa `LUCINDA_DOCS=/srv/praxis/berichte`.
Starten Sie elexis-oob von diesem Verzeichnis aus: `docker-compose up -d`. Docker wird dann die docker-compose.yaml im übergeordneten Verzeichnis finden, aber die .env Datei des aktuellen Verzeichnisses verwenden.