# Stellung analysieren: Details

Diese Seite ergänzt [Stellung analysieren](Stellung-analysieren) für alle, die genauer wissen wollen, wie die App rechnet.

## Die Engine

| | |
|---|---|
| Version | Stockfish 19, „Lite“-Fassung als WebAssembly, ein Rechenstrang |
| Lizenz | GPL-3.0 |
| Download | einmalig etwa 1,9 MB von GitHub, geprüft an einer festen Prüfsumme |
| Varianten | die **3** besten Fortsetzungen |
| Suchtiefe | bis **Tiefe 22**, dann hält Stockfish an |

Desktop, iPhone, iPad und Android nutzen dieselbe Engine und dieselben Einstellungen.

## Was „Tiefe“ heißt

Die Tiefe ist die Suchtiefe, die Stockfish meldet. Angezeigt wird die größte Tiefe der gezeigten Varianten. Jede Variante zeigt den Stand ihrer tiefsten Rechnung; vorläufige Grenzwerte während der Suche lässt die App weg. Ist Tiefe 22 erreicht, rechnet Stockfish nicht weiter, bis du einen Zug machst.

Ändert sich die Stellung, bricht die App die laufende Suche ab und beginnt neu. Bis die ersten neuen Werte da sind, bleibt die alte Anzeige blass stehen.

## So liest du die Bewertung

Die Bewertung steht immer **aus Sicht von Weiß** – egal, wer am Zug ist und wie das Brett gedreht ist.

| Anzeige | Bedeutung |
|---|---|
| +0,37 | Weiß steht um gut ein Drittel Bauer besser |
| −1,20 | Schwarz steht um gut einen Bauern besser |
| ±0,00 | ausgeglichen |
| #3 | Weiß setzt in 3 Zügen matt |
| −#2 | Schwarz setzt in 2 Zügen matt |

- Einheit sind **Bauerneinheiten** mit zwei Stellen nach dem Komma. Stockfish liefert Hundertstel-Bauern, die App teilt durch 100.
- Die Zahl im Kopf ist die Bewertung der besten Variante.
- Ist die Stellung schon matt oder patt, steht dort „Keine Züge mehr möglich“.

## Die Varianten

- Jede Variante zeigt ihre eigene Bewertung und **bis zu 10 Halbzüge** in deutscher Schreibweise (K, D, T, L, S; Rochade 0-0).
- Zugnummern stehen vor jedem Weißzug. Beginnt die Variante mit Schwarz, steht vorn „12…“.
- Die Reihenfolge kommt von Stockfish: oben die beste.
- Hat die Stellung weniger als drei erlaubte Züge, gibt es entsprechend weniger Varianten.

## Pfeil und Klick

- Der **grüne Pfeil** zeigt den ersten Zug der besten Variante.
- Im Explorer zieht ein Klick auf eine Variante ihren ersten Zug.

## Beispiel

Im Explorer gegen Erika Beispiel vom SK Neudorf steht nach 1.e4 c5 2.Sf3 oben „+0,35“. Weiß steht also leicht besser. Die erste Variante beginnt mit „3.d4 cxd4 4.Sxd4“; der grüne Pfeil zeigt d2–d4.

⬅️ Zurück zu [Stellung analysieren](Stellung-analysieren)
