# Codeblöcke für Ghost

Jeder Codeblock im Beitrag bekommt einen Knopf zum Kopieren. Auf Wunsch steht über dem Code der Name der Datei, in die er gehört.

*Code blocks: adds a copy button to every code block. Start the first line with a comment like `// file: nginx.conf` and it becomes a header with the file name.*

## So schreibst du sie

Leg in Ghost eine Code-Karte an und schreib den Code hinein. Der Knopf erscheint von selbst.

Für einen Dateinamen beginnst du die erste Zeile mit einem Kommentar:

```
# datei: docker-compose.yml
services:
  ghost:
    image: ghost:5
```

Erkannt werden die üblichen Kommentarzeichen, also `//`, `#`, `--`, `;`, `/* */` und `<!-- -->`. Die Zeile verschwindet aus dem Code und wird zur Kopfzeile. Kopiert wird nur der Code darunter.

Hast du in der Code-Karte eine Sprache eingestellt und keinen Dateinamen, steht die Sprache in der Kopfzeile. Mit `sprache: false` lässt du sie weg.

## Gut zu wissen

- Im Newsletter und im RSS-Feed bleibt die Kommentarzeile stehen. Sie ist dort ein ganz normaler Kommentar im Code.
- Kann der Browser nicht in die Zwischenablage schreiben, markiert der Helfer den Code, damit die Leserin ihn selbst kopieren kann.
- Ohne Kopfzeile sitzt der Knopf oben rechts im Codeblock. Damit er keinen Code verdeckt, bekommt der Block oben etwas mehr Abstand.

## Einbauen

In Ghost unter Settings, Advanced, Code injection in den Site footer einfügen. Steht dort schon etwas, hilft der Abschnitt [Mehrere Codes hintereinander](../README.md#mehrere-codes-hintereinander).
