# Eröffnungen erkunden: Details

Diese Seite ergänzt [Eröffnungen erkunden](Eroeffnungen-erkunden) für alle, die genauer wissen wollen, wie die App rechnet.

## Welche Partien zählen

- Nur Partien, in denen der Spieler **die gewählte Farbe** hatte. „Er hat Weiß“ zeigt also nur seine Weißpartien.
- Ausgewertet werden die **ersten 30 Halbzüge** jeder Partie (15 Züge pro Seite). Stellungen danach kennt der Explorer nicht.
- Enthält eine Partie einen Zug, den die App nicht lesen kann, endet die Auswertung dieser Partie dort.

## Zugumstellungen

Der Explorer merkt sich **Stellungen**, nicht Zugfolgen. Zwei Stellungen gelten als gleich, wenn gleich sind:

- die Figuren auf dem Brett,
- wer am Zug ist,
- die Rochaderechte,
- ein En-passant-Schlag – aber nur, wenn ein Bauer ihn auch ausführen könnte.

Wie die Stellung entstand, spielt keine Rolle. Erreicht eine Partie dieselbe Stellung mehrmals, zählt sie trotzdem nur einmal.

## Die Zahlen in der Zugliste

| Spalte | So rechnet die App |
|---|---|
| **Anzahl** | Partien, in denen dieser Zug in dieser Stellung kam |
| **Anteil** | Anzahl geteilt durch die Summe aller Züge in dieser Stellung, gerundet auf ganze Prozent |
| **Ergebnis für ihn** | Siege, Remis und Niederlagen – immer aus **seiner** Sicht, auch wenn du am Zug bist |
| **Punkte** | (Siege + halbe Remis) geteilt durch die Partien mit Ergebnis, gerundet auf ganze Prozent |

- Partien ohne Ergebnis („*“) zählen bei der Anzahl, nicht bei den Punkten. Hat keine dieser Partien ein Ergebnis, bleiben die Punkte leer.
- Durch das Runden ergeben die Anteile zusammen nicht immer genau 100 %.
- Für jeden Zug zählt die App auch, wie viele dieser Partien Schnellschach oder Blitz waren. Wie die App das erkennt, steht unter [FIDE-Partien: Details](FIDE-Partien-Details).

**Reihenfolge:** häufigster Zug zuerst. Bei gleicher Anzahl kommt der mit mehr Punkten nach oben, danach entscheidet die Schreibweise.

## Die blasse Vorschau

Der blasse Zug auf dem Brett ist **der oberste Zug der Liste**. Daneben steht sein Anteil, etwa „62 %“.

- Ist **er** am Zug, ist es sein häufigster Zug.
- Bist **du** am Zug, ist es der Zug, den seine Gegner hier am häufigsten gespielt haben.
- Ging keine seiner Partien von hier aus weiter, gibt es keine Vorschau.

## Über der Liste

- **Partien in dieser Stellung** mit Siegen, Remis, Niederlagen und Punkten – gerechnet wie oben.
- **Eröffnungsname:** Die App liest die ECO-Codes aller Partien, die die Stellung erreichten. Sie zeigt die Eröffnung nur, wenn alle Partien mit Code dieselbe haben, dazu die Varianten, die alle gemeinsam haben. In der Grundstellung steht kein Name.

## Beispiel

Erika Beispiel vom SK Neudorf hat Schwarz. Nach 1.e4 sind 10 ihrer Partien bekannt:

| Zug | Anzahl | Anteil | Ergebnis für sie | Punkte |
|---|---|---|---|---|
| 1…c5 | 6 | 60 % | 3 Siege, 2 Remis, 1 Niederlage | 67 % |
| 1…e5 | 3 | 30 % | 1 Sieg, 0 Remis, 2 Niederlagen | 33 % |
| 1…e6 | 1 | 10 % | 1 Remis | 50 % |

Blass auf dem Brett steht 1…c5 mit „60 %“. Bei 1…c5: (3 + 1) ÷ 6 = 67 %.

## Die Partienliste daneben

- Sie zeigt alle seine Partien mit dieser Farbe, die die Stellung erreichten, **neueste zuerst**.
- Öffnest du eine, springt sie zu dem Halbzug, an dem sie die Stellung **zum ersten Mal** erreichte.

⬅️ Zurück zu [Eröffnungen erkunden](Eroeffnungen-erkunden)
