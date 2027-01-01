# Noch einer für Ghost

Unter einem Beitrag steht ein Knopf, der zu einem zufälligen anderen Beitrag mit demselben Tag führt. Das passt gut zu kurzen Texten, die man gern hintereinander liest.

*Another one: a button below the post opens a random other post with the same tag. Leave `rubriken` empty to use the primary tag of every post, or list the tags you want with their own button text.*

## So richtest du ihn ein

Lässt du `rubriken` leer, erscheint der Knopf unter jedem Beitrag und nimmt dessen erstes Tag. Willst du ihn nur in bestimmten Rubriken, trägst du sie mit eigener Beschriftung ein:

```js
rubriken: [{ tag: 'gedanken', knopf: 'Noch ein Gedanke' }]
```

`tag` ist die Adresse des Tags, also das, was in Ghost unter Tags bei Slug steht.

## Gut zu wissen

- Der Helfer fragt die Content API erst, wenn jemand auf den Knopf drückt. Beim bloßen Lesen entsteht keine Anfrage, außer du lässt `rubriken` leer. Dann fragt er einmal nach dem Tag des Beitrags.
- Welche Beiträge schon dran waren, merkt sich der Browser, bis der Tab geschlossen wird. So kommt nicht zweimal derselbe, bevor alle einmal dran waren.
- Den öffentlichen Schlüssel schreibt Ghost selbst in die Seite, solange Portal oder Suche eingeschaltet sind. Sonst gilt dasselbe wie bei den [Reihen](../reihen/).

## Einbauen

In Ghost unter Settings, Advanced, Code injection in den Site footer einfügen. Steht dort schon etwas, hilft der Abschnitt [Mehrere Codes hintereinander](../README.md#mehrere-codes-hintereinander).
