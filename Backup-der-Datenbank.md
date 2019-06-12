Die MySQL Datenbank lässt sich grundsätzlich auf zwei Arten sichern: 

### (Weniger empfohlen): Sicherung des Verzeichnisses, in dem sich die Datenbank befindet. 

Dazu muss man beachten, dass der mysql-Server gestoppt sein muss, damit er nicht gerade dabei ist, die Datenbank zu verändern, während sie kopiert wird. Und man muss sich bewusst sein, dass ein solches Backup nur unter exakt derselben mysql-Version und unter demselben Betriebssystem sicher wiederverstellbar ist. Normalerweise will man das nicht, da ein Backup einige Versions- und Computerwechsel überstehen sollte.

Vorgehen Backup und Restore: Entweder manuell kopieren, oder ein Standard-Backup-Programm verwenden.

### (empfohlen): Erstellen eines SQL-Dumps. 

Damit werden die Daten nicht in einem versionsspezifischen Binärformar gespeichert, sondern als Folge von SQL-Befehlen, geradeso, als würde man jeden Datensatz einzeln in den Server eintippen. Dieses Verfahren funktioniert auch versions- und betriebssystemübergreifend. Der Nachteil ist, dass eine solche Backup-Datei grösser ist, und dass das Backup auch länger dauert. Dafür muss der Server nicht heruntergefahren werden. 

Vorgehen Backup: 

    mysqldump -h hostname -u username -ppasswort -P port datenbankname >dumpfile.sql

wobei -h nur angegeben werden muss, falls die Datenbank sich nicht auf demselben Computer befindet, und -P nur, falls der Port nicht auf dem Standard (3306) eingestellt ist. Beachten Sie, das zwischen p und dem Passwort kein Leerzeichen stehen darf. Man kann -p auch ohne Passwort schreiben, dann wird man interaktiv zur Eingabe aufgefordert.

Vorgehen Restore: 

    mysql -h hostname -u username -ppasswort -P Port
    drop database datenbankname
    create database datenbankname
    use datenbankname
    source /pfad/zum/dumpfile.sql

 Für -h und -P gilt dasselbe wie oben.
 