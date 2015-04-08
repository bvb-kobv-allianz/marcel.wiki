# Ergebnisdateien

## Feldstatistik

Enthält eine Statistik über die in den Daten gefundenen MARC Tags und Subfieldcodes.

| Spalte | Beschreibung |
| ------ | ------------ |
| Tag | Tag mit Subfieldcode |
| Num | Wie häufig ein Feld vorkommt |
| NumRec | Wieviele Sätze ein Feld haben |
| NumRecMul | Wieviele Sätze das Feld mehr als einmal haben |

Hier ein Beispielausschnitt:

    Tag       Num         NumRec                NumRecMul
    001 :  963713, 963713 (100%), multiple:      0 (  0%)
    005 :  963713, 963713 (100%), multiple:      0 (  0%)
    006 :  124662, 124662 ( 12%), multiple:      0 (  0%)
    007 :   72003,  72002 (  7%), multiple:      1 (  0%)
    008 :  963713, 963713 (100%), multiple:      0 (  0%)
    010a:      13,     13 (  0%), multiple:      0 (  0%)
    013a:       2,      2 (  0%), multiple:      0 (  0%)
    0152:     296,    214 (  0%), multiple:     82 (  0%)

## Fehlerstatistik

Enthält eine Statistik über die Anzahl der unterschiedlichen, gefundenen Fehler.

## Fehlersätze

Diese Datei enthält ein Mapping zwischen Satzkennungen und Fehlerbezeichnungen. Damit kann herausgefunden werden, welche Sätze einen bestimmten Fehler aufweisen oder welche Fehler ein Satz hat.