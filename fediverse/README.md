# Fediverse-Knopf für Ghost

Bringt deine Leserinnen zum Folgen oder Teilen auf ihren eigenen Server, zum Beispiel bei Mastodon.

*Fediverse button: link any text to #fediverse-folgen (follow) or #fediverse-teilen (share). Readers enter their server and continue there.*

## So benutzt du ihn

Verlinke ein Wort oder einen Button in Ghost mit `#fediverse-folgen` oder `#fediverse-teilen`. Das geht im Beitrag und auch im Menü.

Im Newsletter brauchst du die ganze Adresse, also zum Beispiel `https://deine-domain.de/#fediverse-folgen`. Beim Öffnen der Seite erscheint das Fenster dann von selbst.

Hast du im Ghost-Profil dein Handle geändert, trag es bei `handle` ein. Sonst nimmt der Code `@index@` und deine Domain.

## Gut zu wissen

- Gibt jemand das volle Handle ein, fragt der Browser den Server nach der richtigen Adresse (Webfinger). Bei einem bloßen Servernamen nimmt er die Adresse, die Mastodon benutzt.
- Teilen funktioniert mit Mastodon und allen Diensten, die dieselbe Adresse anbieten.

## Einbauen

In Ghost unter Settings, Advanced, Code injection in den Site footer einfügen. Steht dort schon etwas, hilft der Abschnitt [Mehrere Codes hintereinander](../README.md#mehrere-codes-hintereinander).
