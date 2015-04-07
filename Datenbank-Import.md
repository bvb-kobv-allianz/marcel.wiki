# Importieren in MySQL Datenbank

Zusätzlich zur einfachen Analyse können die Daten in MySQL importiert werden. Dazu kann die Option '-i' bzw. '--import' verwendet werden.

    marcel -i beispiel.xml

In diesem Fall wird versucht mit MySQL und localhost:3306 zu kommunizieren und die Daten in der Datenbank **marcel** zu speichern. Andere Informationen können als Optionen übergeben werden.

    marcel -i --dbname marcel --dbhost localhost --dbport 3306 -u marceluser -p beispiel.xml

Die Option '**-p**' sorft dafür, daß MARCel nach dem Passwort für den Datenbankzugriff fragt.

## Konfigurationsdatei für Datenbankzugriff

Statt die Parameter für den Datenbankzugriff auf der Kommandozeile angeben zu müssen, können sie auch in einer Konfigurationsdatei abgelegt werden. Dafür muss im Homeverzeichnis des Nutzers das Unterverzeichnis `.marcel` angelegt und die Parameter dort in der Datei `database.properties`     (`~/.marcel/database.properties`) gespeichert werden.

    database.username=marceluser
    database.password=
    database.host=localhost
    database.port=3306
    database.name=marcel
 
Anschliessend kann der Import ohne weitere Optionen, einfach nur mit '-i' aktiviert werden.

    marcel -i b3kat

## Datenbank vorbereiten

Um MARCel mit eingeschränktem Zugriff auf MySQL nutzen zu können, muss man eine Datenbank anlegen. Der Standardname ist **marcel**, aber jeder andere Name ist auch möglich und muss dann als Parameter an MARCel übergeben werden.

    CREATE DATABASE IF NOT EXITS marcel CHARACTER SET utf8

Für den Zugriff wird dann noch ein Nutzer benötigt.

    CREATE USER 'marceluser'@'localhost' identified by '<passwd>'

Der Nutzer sollte vollen Zugriff auf die Datenbank **marcel** bekommen, um Tabellen auch löschen und wieder anlegen zu können.

    grant all privileges on marcel.* to 'marceluser'@'localhost'