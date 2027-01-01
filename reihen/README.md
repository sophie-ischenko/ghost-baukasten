# Reihen für Ghost

Zeigt über dem Beitrag „Teil 2 von 5“ mit einer aufklappbaren Liste und am Ende den Link zum nächsten Teil.

*Series: give all parts the same internal tag such as "#Reihe Cooking" and the box appears automatically. Change `tagAnfang` if you prefer another prefix, for example `series-` for "#Series Cooking".*

## So richtest du eine Reihe ein

Gib jedem Teil in Ghost dasselbe interne Tag, zum Beispiel `#Reihe Oxygen für Einsteigerinnen`. Mehr ist nicht nötig. Der Text hinter „Reihe“ wird zum Namen der Reihe.

Gezeigt werden nur veröffentlichte Teile, sortiert nach Datum. Sobald ein neuer erscheint, steht er in allen anderen mit drin.

## Gut zu wissen

- Der Helfer braucht die Content API von Ghost. Den öffentlichen Schlüssel dafür schreibt Ghost selbst in die Seite, solange Portal oder Suche eingeschaltet sind. Sonst legst du unter Integrations eine eigene Integration an und trägst den Content API Key bei `schluessel` ein. Dieser Schlüssel darf öffentlich sein, der Admin API Key niemals.
- Bei einer Reihe mit nur einem veröffentlichten Teil erscheint nichts.

## Einbauen

In Ghost unter Settings, Advanced, Code injection in den Site footer einfügen. Steht dort schon etwas, hilft der Abschnitt [Mehrere Codes hintereinander](../README.md#mehrere-codes-hintereinander).
