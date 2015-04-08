# Installation

## Windows (ab XP)

Für die Installation ist die MARCel ZIP-Datei in einen beliebigen Ordner auszupacken, z.B. `C:\Java`. Dabei wird dort ein Ordner angelegt, der die zu MARCel gehörenden Resourcen und Skripte enthält.
Anschließend muß die Umgebungsvariable `MARCEL_HOME` auf den Pfad zum MARCel Ordner gesetzt werden.
Der Pfad `%MARCEL_HOME%\bin` für die MARCel Skripte muß anschliessend zur `PATH` Umgebungsvariable hinzugefügt werden.

Auf der Konsole (Windows-Taste+R und dann cmd eingeben) `marcel -v` ausführen, um die Installation zu prüfen.

Umgebungsvariablen erstellt oder bearbeitet man in Windows, indem man einen Rechtsklick auf den "Arbeitsplatz" ausführt und auf "Eigenschaften" geht. Die Registerkarte "Erweitert" bietet dann Zugriff auf die "Umgebungsvariablen". Die für MARCel notwendigen Umgebungsvariablen sollten in der Regel nur für den Nutzer und nicht das gesamte System angelegt werden.

Umgebungsvariable | Beispielwert | Kommentar
----------------- | ------------ | ----------
`JAVA_HOME`         | `C:\Programme\Java\Jre1.7.0_51` | Pfad zur JRE Installation
`MARCEL_HOME`       | `C:\Java\marcel-0.1`            | Pfad zur MARCel Installation
`PATH`              | `%PATH%,%MARCEL_HOME%\bin`      | Standard Umgebungsvariable

## Unix-basierte Systeme (Linux, Solaris, Mac OS-X)

Für die Installation das Distributions Archive (`.tar.gz`) in einen beliebigen Ordner auspacken, z.B. `/usr/local/marcel` oder auch `%HOME/.marcel` für nur einen Nutzer in dessen Home Verzeichnis.
Anschließend muß die Umgebungsvariable `MARCEL_HOME` auf den Pfad zur `MARCel` Installation gesetzt werden, z.B. `export MARCEL_HOME=/usr/local/marcel`.
Der bin Ordner von MARCel muss zur `%PATH%` Variable hinzugefügt werden, z.B. 

`export PATH=$PATH:$MARCEL_HOME/bin`.

Außerdem sollte `JAVA_HOME` gesetzt sein, und `$JAVA_HOME/bin` sollte in der `PATH` Umgebungsvariable gesetzt sein.

Auf der Konsole `marcel -v` ausführen, um die Installation zu überprüfen.