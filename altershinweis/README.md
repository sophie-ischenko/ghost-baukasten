# Altershinweis für Ghost

Zeigt über einem Beitrag, wann du ihn zuletzt geprüft hast, sobald das länger her ist.

*Age note: shows when a post was last updated once it is older than the number of months you set.*

## So funktioniert es

Ghost schreibt in jeden Beitrag, wann er zuletzt bearbeitet wurde. Liegt das mehr als zwölf Monate zurück, erscheint der Hinweis. Liest du den Beitrag durch und speicherst ihn neu, verschwindet er.

## Anpassen

- `monate` bestimmt das Alter.
- `nurBei` und `nichtBei` nehmen Tag-Adressen, zum Beispiel `['anleitungen']`. Dafür muss dein Theme die Tags als Klassen an den body schreiben, was die meisten tun.

## Einbauen

In Ghost unter Settings, Advanced, Code injection in den Site footer einfügen. Steht dort schon etwas, hilft der Abschnitt [Mehrere Codes hintereinander](../README.md#mehrere-codes-hintereinander).
