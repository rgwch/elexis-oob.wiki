Die MySQL Datenbank lässt sich grundsätzlich auf zwei Arten sichern: 

1. (Weniger empfohlen): Sicherung des Verzeichnisses, in dem sich die Datenbank befindet. Dazu muss man beachten, dass der mysql-Server gestoppt sein muss, damit er nicht gerade dabei ist, die Datenbank zu verändern, während sie kopiert wird. Und man muss sich bewusst sein, dass ein solches Backup nur unter exakt derselben mysql-Version und unter demselben Betriebssystem sicher wiederverstellbar ist. Normalerweise will man das nicht, da ein Backup einige Versions- und Computerwechsel überstehen sollte.

1. (empfohlen): Erstellen eines SQL-Dumps. Damit werden die Daten nicht in einem versionsspezifischen Binärformar gespeichert, sondern als Folge von SQL-Befehlen, geradeso, als würde man jeden Datensatz einzeln in den Server eintippen. Dieses Verfahren funktioniert auch versions- und betriebssystemübergreifend. Der Nachteil ist, dass eine solche Backup-Datei grösser ist, und dass das Backup auch länger dauert. Dafür muss der Server nicht heruntergefahren werden. 


