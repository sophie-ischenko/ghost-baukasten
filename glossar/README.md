# Glossar für Ghost

Erklärt Fachwörter direkt im Artikel. Die Erklärungen pflegst du auf einer ganz normalen Ghost-Seite.

*Glossary: explains terms inside your posts. The definitions live on a normal Ghost page.*

## So richtest du es ein

1. Leg eine öffentliche Seite mit der Adresse `/glossar/` an.
2. Jeder Begriff ist dort eine Überschrift (H2 oder H3), darunter steht ein Absatz mit der Erklärung. Mehrere Schreibweisen trennst du mit Leerzeichen und Schrägstrich, zum Beispiel `Repository / Repo`.
3. Füge den Code in den Site footer ein.

Setzt du im Beitrag selbst einen Link auf einen Eintrag, zum Beispiel `/glossar/#repository-repo`, bekommt er dieselbe Markierung mit Erklärung.

Liegt deine Seite woanders, änderst du `glossarPfad` am Anfang des Skripts.

## Einbauen

In Ghost unter Settings, Advanced, Code injection in den Site footer einfügen. Steht dort schon etwas, hilft der Abschnitt [Mehrere Codes hintereinander](../README.md#mehrere-codes-hintereinander).
