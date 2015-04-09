# Datenbankschema

[[images/marcel_schema_0.1.png]]

## Tabellen

| Tabelle | Beschreibung |
| ------- | ------------ |
| record | Enthält UID und Leader für verarbeitete Datensätze |
| subfields_xxx | Eine Tabelle für jedes Tag. Dadurch lässt sich der Inhalt eines Tags in den Datensätzen effizienter analysieren. |
| controlfield | Kontrollfelder |
| non_valid | **Nicht genutzt momentan.** Enthielt Fehlermeldungen der Validierung. |
| trash | **Nicht genutzt momentan.** XML der Datensätze, die keine UID hatten. |
| fields | **Nicht genutzt momentan.** Ansonsten Feldstatistik. |
| categories | **Nicht genutzt momentan.** |
| all_uids | Enthält UIDs sämtlicher Datensätze. |