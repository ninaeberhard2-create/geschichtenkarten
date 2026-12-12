# Geschichtenkarten

Ein Erzählspiel mit Bildkarten im Risografie-Look. Runde für Runde kommen neue Karten auf den Tisch, und daraus wird gemeinsam eine Geschichte erzählt.

## So wird gespielt

1. Auf dem Startbildschirm 3 oder 4 Runden und 1–3 Karten pro Runde wählen.
2. „Los geht’s“: Die erste Reihe beginnt immer mit einer Figur.
3. „Weiter“ legt die nächste Reihe. Über jeder Reihe steht ein Satzanfang.
4. Ein Tipp auf eine Karte tauscht ihr Motiv, die Kartenart bleibt.
5. Über das Menü: weiterspielen, neu mischen oder zurück zum Start.

## Kartenarten

Die Papierfarbe zeigt die Zutat der Geschichte:

| Kartenart | Farbe |
|---|---|
| Figuren | Gelb |
| Orte | Hellgrün |
| Dinge | Rosa |
| Ereignisse | Mint |

## Erzählschemen

Jedes Spiel folgt einem zufällig gewählten Schema. Es bestimmt pro Runde den Satzanfang und welche Kartenarten kommen:

- **Story Spine** (nach Kenn Adams): Es war einmal … / Bis eines Tages … / Deshalb … / Bis schließlich …
- **Heldenreise** (nach Campbell und Vogler, verkürzt): gewohnte Welt / Ruf ins Abenteuer / Prüfung / Rückkehr
- **Spannungsbogen**: Wer, wo, wann? / Es wird spannend / Höhepunkt / Schluss
- **Kishōtenketsu** (ohne Konflikt): Da ist … / Jeden Tag … / Ganz unerwartet … / Und so hängt alles zusammen …

Höchstens drei Figuren pro Geschichte.

## Kontrast

Schwarz trägt die Lesbarkeit: mindestens 10 : 1 zum Kartenpapier und 3,5 : 1 zu jeder Füllfarbe. Das Hintergrundraster bleibt mit höchstens 1,6 : 1 bewusst blass.

## Dateien

- `index.html`: das ganze Spiel, ohne Build-Schritt
- `icons.json`: die Motive als SVG-Pfade mit Name und Kartenart

Lokal starten: Weil `icons.json` per `fetch` geladen wird, braucht es einen kleinen Webserver, zum Beispiel `python3 -m http.server` im Ordner. Dann `http://localhost:8000` öffnen.

## Lizenz der Illustrationen

Die Motive stammen von [game-icons.net](https://game-icons.net) (Autor:innen u. a. Lorc, Delapouite und weitere) und stehen unter [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Sie wurden für das Spiel eingefärbt und im Risografie-Stil gerastert.
