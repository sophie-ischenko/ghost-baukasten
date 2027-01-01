# Ghost-Baukasten

Kleine Helfer für [Ghost](https://ghost.org), die du ohne Programmieren in deine Seite einbaust. Jeder Helfer ist eine einzelne HTML-Datei zum Kopieren.

*Small, dependency-free helpers for Ghost. Each one is a single HTML file you paste into Code injection. Texts switch between German and English with the language of your site. Every folder has its own README with a short English summary.*

## Was drin ist

| Helfer | Was er macht | Wohin damit |
|---|---|---|
| [Fußnoten](fussnoten/) | Ein Tipp auf die Zahl zeigt die Quelle direkt im Text | Site footer |
| [Reihen](reihen/) | Zeigt „Teil 2 von 5“ mit allen Teilen und dem nächsten am Ende | Site footer |
| [Checklisten](checklisten/) | Macht aus einer Aufzählung eine Liste zum Abhaken und Ausdrucken | Site footer |
| [Zwei-Klick-Einbettung](zwei-klick/) | Videos und Podcasts laden erst nach einem Klick | Site footer |
| [Fediverse-Knopf](fediverse/) | Bringt Leserinnen zum Folgen oder Teilen auf ihren eigenen Server | Site footer |
| [Zitatkarte](zitatkarte/) | Macht aus einem markierten Satz ein Bild zum Teilen | Site footer |
| [Altershinweis](altershinweis/) | Weist bei lange nicht geprüften Beiträgen darauf hin | Site footer |
| [Entscheidungshilfe](entscheidungshilfe/) | Ein paar Fragen zum Durchklicken mit Ergebnis | HTML-Karte |
| [Bild-Zoom](bild-zoom/) | Bilder im Beitrag groß antippen | Site footer |
| [Glossar](glossar/) | Erklärt Fachwörter direkt im Text | Site footer |
| [Frag-mich-Knopf](frag-mich/) | Lädt am Ende des Beitrags ein, per Mail nachzufragen | Site footer |
| [Noch einer](noch-einer/) | Führt zu einem zufälligen anderen Beitrag derselben Rubrik | Site footer |
| [Codeblöcke](codebloecke/) | Kopierknopf für Code, auf Wunsch mit Dateiname darüber | Site footer |
| [Vorher und Nachher](vorher-nachher/) | Zwei Bilder werden zum Vergleich mit Schieberegler | Site footer oder einzelner Beitrag |
| [Tastenkürzel](tastenkuerzel/) | Aus [Strg]+[C] werden gezeichnete Tasten | Site footer oder einzelner Beitrag |
| [Varianten](varianten/) | Abschnitte wie macOS und Windows werden zu Reitern | Site footer oder einzelner Beitrag |

## Einbauen

1. Öffne den Ordner des Helfers und kopiere den ganzen Inhalt der HTML-Datei.
2. Geh in Ghost in die Einstellungen, unter Advanced auf Code injection und dort auf Site footer.
3. Füge den Code ein. Steht dort schon etwas, lies erst den Abschnitt [Mehrere Codes hintereinander](#mehrere-codes-hintereinander).
4. Speichere und öffne einen Beitrag.

## Mehrere Codes hintereinander

*Several snippets in one field: keep what is there, put the cursor behind the last character and paste the new block below it. Every block starts with ANFANG (start) and ends with ENDE (end). Never paste one block inside another. The order of these helpers does not matter.*

Für jeden Bereich gibt es in Ghost nur ein Feld. Mehrere Codes stehen darin untereinander, jeder vollständig für sich.

```html
<!-- ANFANG Bild-Zoom -->
<style> … </style>
<script> … </script>
<!-- ENDE Bild-Zoom -->

<!-- ANFANG Fußnoten -->
<style> … </style>
<script> … </script>
<!-- ENDE Fußnoten -->
```

So kommt ein neuer dazu:

1. Kopiere den bisherigen Inhalt des Feldes in eine reine Textdatei. Das ist deine Sicherung.
2. Setz den Cursor hinter das letzte Zeichen und füge eine Leerzeile ein.
3. Füge den neuen Code vollständig ein, von `ANFANG` bis `ENDE`.
4. Speichere und prüfe den neuen Helfer und einen alten.

Gut zu wissen:

- **Reihenfolge.** Sie ist bei diesen Helfern egal. Bei fremdem Code gilt, was in dessen Anleitung steht.
- **Farben.** Jeder Block hat seine eigenen. Änderst du sie in einem, bleiben die anderen, wie sie sind.
- **Doppelt eingefügt.** Dann arbeitet nur der obere Block. Ersetze bei einer neuen Fassung deshalb den alten Block und häng den neuen nicht darunter.
- **Nach dem Einfügen sind zwei Helfer stumm.** Meistens fehlt einem Block das Ende. Nimm den letzten wieder heraus und kopiere ihn neu, am besten mit dem Knopf „Copy raw file“ über der Datei.
- **Keine Textverarbeitung dazwischen.** Word und ähnliche Programme verändern Anführungszeichen, und der Code funktioniert danach nicht mehr.

### Alles auf einmal

Brauchst du viele Helfer, nimm `baukasten-komplett.html`. Farben und Textbereich stellst du dort nur einmal ein. Entferne dann die einzelnen Blöcke. Für den Frag-mich-Knopf trägst du im Block EINSTELLUNGEN noch deine Mailadresse ein. Der Code ist in dieser Datei verkleinert, lesbar steht er in den Ordnern der Helfer.

Nicht enthalten sind die Entscheidungshilfe und das Glossar sowie die drei Helfer, die meist nur ein einzelner Beitrag braucht. Das sind Vorher und Nachher, Tastenkürzel und Varianten.

### Nur in einem Beitrag

*Ghost stores at most 65,535 characters per code injection field. Helpers you need in one post only go into that post: Post settings, Code injection, Post footer.*

Ghost nimmt in jedem Feld höchstens 65.535 Zeichen an. Alle Helfer zusammen passen dort nicht hinein. Was nur ein Beitrag braucht, fügst du deshalb in den Einstellungen dieses Beitrags ein, unter Code injection im Feld Post footer. Dann lädt es auch nur dort.

Wie das aussieht, zeigt dir `demo/index.html`. Lade das Repository herunter und öffne die Datei im Browser.

## Anpassen

Ganz oben in jeder Datei stehen die Farben, im Skript folgt der Block EINSTELLUNGEN. Mehr musst du normalerweise nicht anfassen.

Findet ein Helfer deinen Text nicht, heißt der Textbereich in deinem Theme anders. Trag den Namen dann bei `inhalt` ein.

## Was mir dabei wichtig ist

- Nichts wird von fremden Servern geladen, solange niemand ausdrücklich darauf klickt.
- Es gibt kein Tracking. Was sich ein Helfer merkt, bleibt im Browser der Leserin.
- Ohne JavaScript und im Newsletter bleibt der Beitrag lesbar.
- Alles lässt sich mit der Tastatur bedienen.

## Getestet

Mit Chromium auf dem Computer und in Handygröße. Der Code benutzt `color-mix()`, `:has()` und `<dialog>`, also Dinge, die aktuelle Browser kennen. Probier ihn in deinem Theme aus, bevor du dich darauf verlässt.

## Wer dahintersteckt

Sophie Ischenko, Informatikerin und Gründerin von [Fundament Studio](https://fundament-studio.de). Die Geschichten zu den Helfern stehen in meinem Hub unter [sophie-ischenko.de](https://sophie-ischenko.de).

## Lizenz

MIT, siehe [LICENSE](LICENSE). Du darfst den Code benutzen und verändern, auch für Kundenseiten.
