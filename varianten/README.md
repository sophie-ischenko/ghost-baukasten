# Varianten für Ghost

Abschnitte unter Überschriften wie „macOS“, „Windows“ und „Linux“ werden zu Reitern. Die Leserin sieht nur die Variante, die sie braucht, und ihre Wahl gilt auch für die nächsten Beiträge.

*Variants: consecutive headings of the same level that belong to one group in `gruppen` (for example macOS, Windows, Linux) become tabs. The choice is remembered in the reader's browser.*

## So schreibst du sie

Schreib die Abschnitte ganz normal untereinander, jeder mit einer eigenen Überschrift auf derselben Ebene:

```
### macOS
Öffne das Terminal …

### Windows
Öffne die PowerShell …
```

Stehen mindestens zwei Überschriften einer Gruppe direkt hintereinander, entstehen daraus Reiter. Ein Abschnitt reicht bis zur nächsten Überschrift gleicher oder höherer Ebene oder bis zu einer Trennlinie. Willst du danach mit normalem Text weitermachen, setz also eine Trennlinie oder eine neue Überschrift.

Welche Überschriften zusammengehören, legst du bei `gruppen` fest. Die Groß- und Kleinschreibung ist dabei egal.

## Gut zu wissen

- Die Wahl liegt im Browser der Leserin und gilt für alle Beiträge mit derselben Gruppe.
- Beim ersten Besuch wählt der Helfer das Betriebssystem vor, auf dem gerade gelesen wird. Mit `erkennen: false` nimmt er immer den ersten Reiter.
- Im Newsletter und ohne JavaScript stehen die Abschnitte einfach untereinander.
- Die Reiter lassen sich mit den Pfeiltasten wechseln.

## Einbauen

In Ghost unter Settings, Advanced, Code injection in den Site footer einfügen. Steht dort schon etwas, hilft der Abschnitt [Mehrere Codes hintereinander](../README.md#mehrere-codes-hintereinander).
