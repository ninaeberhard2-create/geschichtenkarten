# Tiny Tales

**Geschichtenkarten**

Ein Erzählspiel mit Bildkarten im Risografie-Look. Runde für Runde kommen neue Karten auf den Tisch, und daraus wird gemeinsam eine Geschichte erzählt.

## So wird gespielt

1. Beim ersten Öffnen führt eine kurze Einführung durch das Spiel. Später lässt sie sich über „Einführung ansehen“ wieder aufrufen.
2. Auf dem Startbildschirm ein Erzählschema wählen, auslosen lassen oder „Eigene Regeln“ einstellen.
3. „Los geht’s“: Die erste Karte ist immer eine Figur. „Weiter“ legt die nächste Reihe, darüber steht ein Satzanfang.
4. Ein Tipp auf eine Karte tauscht ihr Motiv, die Kartenart bleibt.
5. Über das Menü: weiterspielen, Schema nachlesen, neu mischen oder zurück zum Start.

## Kartenarten

Die Papierfarbe zeigt die Zutat der Geschichte:

| Kartenart | Farbe |
|---|---|
| Figuren | Gelb |
| Orte | Hellgrün |
| Dinge | Rosa |
| Ereignisse | Mint |

## Erzählschemen

Der gemeinsame Kern der Modelle ist: Ausgangslage, dann eine Störung, dann ein Weg oder eine Prüfung, dann die Auflösung. Kishōtenketsu ist das Gegenmodell ohne Konflikt. Jedes Schema legt die Zahl der Runden fest und pro Runde den Satzanfang, die Kartenarten und die Kartenzahl. Wenige Karten setzen einen Wendepunkt, viele Karten öffnen die Welt. Zu jedem Schema gibt es im Spiel eine Anleitung mit Beispielgeschichte.

Die Runden folgen den Phasen des jeweiligen Modells, jedes Schema hat 8 Karten.

| Schema | Runden | Karten pro Runde |
|---|---|---|
| Story Spine (nach Kenn Adams): Es war einmal … / Jeden Tag … / Bis eines Tages … / Deshalb … / Bis schließlich … | 5 | 2 · 1 · 1 · 2 · 2 |
| Heldenreise (nach Campbell und Vogler, verkürzt): gewohnte Welt / Ruf ins Abenteuer / Prüfung / Rückkehr | 4 | 2 · 1 · 3 · 2 |
| Spannungsbogen: Wer, wo, wann? / Es wird spannend / Höhepunkt / Schluss | 4 | 3 · 2 · 1 · 2 |
| Kishōtenketsu (ohne Konflikt): Da ist … / Jeden Tag … / Ganz unerwartet … / Und so hängt alles zusammen … | 4 | 2 · 3 · 1 · 2 |

**Eigene Regeln:** 2 bis 6 Runden, pro Runde 1 bis 3 Karten. Die Kartenarten werden gemischt, die erste Karte ist eine Figur. Die Satzanfänge sind allgemein gehalten: Am Anfang … / Dann … / Plötzlich … / Am Ende ….

Höchstens drei Figuren pro Geschichte.

## Kontrast

Schwarz trägt die Lesbarkeit: mindestens 10 : 1 zum Kartenpapier und 3,5 : 1 zu jeder Füllfarbe. Das Hintergrundraster bleibt mit höchstens 1,6 : 1 bewusst blass.

## Dateien

- `index.html`: das ganze Spiel, ohne Build-Schritt
- `icons.json`: die Motive als SVG-Pfade mit Name und Kartenart

Lokal starten: Weil `icons.json` per `fetch` geladen wird, braucht es einen kleinen Webserver, zum Beispiel `python3 -m http.server` im Ordner. Dann `http://localhost:8000` öffnen.

## Lizenz der Illustrationen

Die Motive stammen von [game-icons.net](https://game-icons.net) (Autor:innen u. a. Lorc, Delapouite und weitere) und stehen unter [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Sie wurden für das Spiel eingefärbt und im Risografie-Stil gerastert.
