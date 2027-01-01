# Zwei-Klick-Einbettung für Ghost

Videos und Podcast-Folgen laden erst, wenn jemand auf den Knopf drückt. Vorher geht keine Anfrage an den Anbieter.

*Two-click embeds: put a plain link to YouTube, Vimeo, Spotify, Apple Podcasts or SoundCloud in its own paragraph. Nothing is loaded from the provider until the reader presses the button.*

## So schreibst du sie

Schreib einen eigenen Absatz, der nur aus einem Link besteht, zum Beispiel „Rundgang durch Ghost“ mit dem Link zum YouTube-Video. Benutz dafür **nicht** die Einbettung von Ghost. Die lädt sofort, und kein Skript kann das zuverlässig aufhalten.

Findet der Helfer in einem Beitrag noch solche direkten Einbettungen, schreibt er einen Hinweis in die Konsole deines Browsers.

## Unterstützt

YouTube (über youtube-nocookie.com), Vimeo, Spotify, Apple Podcasts und SoundCloud. Weitere Anbieter ergänzt du bei `weitereAnbieter` nach demselben Muster wie in der Liste ANBIETER.

## Gut zu wissen

- Trag bei `datenschutz` die Adresse deiner Datenschutzerklärung ein und nenne die Anbieter dort.
- Ob dir diese Lösung rechtlich genügt, klärst du am besten mit einer Anwältin. Sie ist ein technischer Baustein und keine Rechtsberatung.

## Einbauen

In Ghost unter Settings, Advanced, Code injection in den Site footer einfügen. Steht dort schon etwas, hilft der Abschnitt [Mehrere Codes hintereinander](../README.md#mehrere-codes-hintereinander).
