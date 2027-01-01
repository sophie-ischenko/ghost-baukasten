# Frag-mich-Knopf für Ghost

Am Ende eines Beitrags steht eine kleine Box mit dem Knopf „Frag mich dazu“. Er öffnet das Mailprogramm der Leserin, der Titel des Beitrags steht schon im Betreff und die Adresse des Beitrags in der ersten Zeile.

*Ask-me button: adds a box at the end of a post that opens an email with the post title as subject. Enter your address at `adresse`. Links to `#frag-mich` do the same anywhere on the site.*

## So richtest du ihn ein

Trag im Block EINSTELLUNGEN bei `adresse` deine Mailadresse ein. Ohne sie bleibt der Helfer stumm und schreibt einen Hinweis in die Konsole.

Mit `nurBei` und `nichtBei` legst du fest, unter welchen Tags die Box erscheint, zum Beispiel `nurBei: ['anleitungen']`.

## Gut zu wissen

- Jeder Link auf `#frag-mich` öffnet ebenfalls die vorbereitete Mail, im Beitrag genauso wie im Menü. Mit `amEnde: false` gibt es nur diese Links und keine Box.
- Über deine Seite wird nichts verschickt. Die Mail schreibt die Leserin in ihrem eigenen Programm, du brauchst also kein Kommentarsystem und keinen Dienst dafür.
- Deine Mailadresse steht im Quelltext der Seite. Nimm am besten eine Adresse, die du dafür gern öffentlich zeigst.

## Einbauen

In Ghost unter Settings, Advanced, Code injection in den Site footer einfügen. Steht dort schon etwas, hilft der Abschnitt [Mehrere Codes hintereinander](../README.md#mehrere-codes-hintereinander).
