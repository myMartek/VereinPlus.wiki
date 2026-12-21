# Mannschaftskämpfe: Details

Diese Seite ergänzt [Mannschaftskämpfe](Mannschaftskaempfe) für alle, die genauer wissen wollen, wie die App rechnet.

## Was ein Einzelergebnis ist

Jede Zeile ist eine Partie: Spieler, Saison, Mannschaft, Brett, Punkte, DWZ des Gegners und, wenn bekannt, der Spieltag. Die Saison steht mit ihrem Startjahr, „2025“ heißt also 2025/26.

<!-- app: ergebnisse.bearbeiten -->
## Ergebnisse aus einer Datei

Eine Excel- oder CSV-Datei braucht mindestens Spielername, Jahr und Punkte. Mannschaft, Brett und DWZ des Gegners sind dazu möglich; die Spalte DWZ gilt als DWZ des Gegners. Vor dem Import wählst du die Jahre (mit „Alle“ und „Keine“) und eine von zwei Arten:

- **Fehlende ergänzen:** Die App übernimmt nur, was noch fehlt.
- **Gewählte Jahre ersetzen:** Die Ergebnisse der gewählten Jahre werden durch die aus der Datei ersetzt.

 Gleich ist ein Ergebnis, wenn Spieler, Saison, Mannschaft, Brett, Punkte und Gegner-DWZ übereinstimmen. Stehen zwei gleiche Partien in der Datei, zählt die App sie einzeln.

<!-- app: ergebnisse.bearbeiten -->
## Ergebnisse vom Ergebnisdienst

Der Abruf liest alle Begegnungen des Vereins vom 1. Juli bis zum 30. Juni, zu denen es einen Spielbericht gibt.

- **Eigene Seite:** Die App erkennt, ob ihr Heim- oder Gastmannschaft seid. Spielen zwei eigene Mannschaften gegeneinander, liest sie beide Seiten.
- **Mannschaft:** Aus „SC Musterstadt 2“ wird „2“. Jugend- und Seniorenligen bekommen „Jugend“ oder „Senioren“ davor.
- **Punkte:** 1, ½ oder 0 aus dem Spielbericht.
- **Gegner-DWZ:** die Zahl vor der Klammer, also die DWZ zur Aufstellung.
- **Schreibweise:** Kennt die App einen Namen schon, etwa von einem Mitglied, nimmt sie dessen Schreibweise.
- **Kampflose Partien** übernimmt die App nicht. Sie zählt sie nur und nennt die Zahl im Dialog.
- **Leere Bretter** und Bretter ohne Ergebnis fallen weg.
- **Nicht genehmigte Berichte** stehen mit einem Hinweis im Dialog.

### Neu, vorhanden oder abweichend

| Status | Bedeutung | Vorauswahl |
|---|---|---|
| neu | so noch nicht in der App | angehakt |
| vorhanden | genau so schon da | nicht angezeigt (auf Wunsch einblendbar) |
| abweichend | vermutlich dieselbe Partie mit einem Tippfehler | selbst anhaken |

„Abweichend“ heißt: gleicher Spieler, gleiche Saison, gleiche Mannschaft, und mindestens Brett, Ergebnis oder Gegner-DWZ stimmen überein. Eine gleiche Gegner-DWZ wiegt doppelt so schwer wie Brett oder Ergebnis. Die ähnlichsten Paare werden zuerst zugeordnet, jeder vorhandene Eintrag nur einmal. Übernimmst du ein abweichendes Ergebnis, ersetzt es den alten Eintrag.

Fehlt bei einem vorhandenen Ergebnis nur der Spieltag, trägt die App ihn nach.

## Wie Einzelergebnisse zu Kämpfen werden

- **Mit Spieltag** gehört zusammen, was Saison, Mannschaft und Datum teilt.
- **Ohne Spieltag** zählt die Reihenfolge der Datei: Aufeinanderfolgende Zeilen einer Mannschaft mit steigendem Brett bilden einen Kampf.
- Zeilen ohne Datum mitten in einem datierten Kampf übernehmen dessen Spieltag.

Kennt der Spielplan für diese Mannschaft und diesen Tag eine Begegnung, stehen Gegner und Endstand dabei. Der Endstand steht aus eurer Sicht, eure Brettpunkte zuerst.

## Unplausible Gegner-DWZ

Eine Gegner-DWZ unter 300 oder über 3000 ist vermutlich ein Tippfehler. Die App zeigt dann einen Knopf, der nur diese Zeilen auflistet. Solche Partien zählen nicht für die Leistung. Eine leere DWZ oder 0 gilt als unbekannt, nicht als Fehler.

## Aufstellung

| Quelle | So entsteht sie |
|---|---|
| Meldung beim Verband | Brett ist der gemeldete Rang. Ränge über der Brettzahl stehen unter „Ersatz laut Meldung“. Brettzahl ist das höchste Brett, das die Mannschaft in dieser Saison gespielt hat. Unter „Ausgeholfen“ steht, wer laut Ergebnissen für die Mannschaft gespielt hat, aber nicht in ihrer Meldung steht. |
| Aus Ergebnissen | Jeder Spieler steht in der Mannschaft, in der er in der gewählten Saison am häufigsten gespielt hat, dort an seinem häufigsten Brett. Bei Gleichstand gilt die niedrigere Mannschaft und das niedrigere Brett. |

Die Wahl gibt es nur, wenn eine Meldung geladen ist. Sonst leitet die App die Aufstellung aus den Ergebnissen ab.

Je Mannschaft stehen Saison und alle Spielzeiten nebeneinander. Der DWZ-Schnitt im Kopf zählt Stamm und gemeldeten Ersatz, nicht die Aushilfen. Die Rangliste daneben sortiert die Spieler der Saison nach Leistung. Wer keine Leistung hat, steht dahinter, nach Punkten geordnet.

Wie Punkte, Quote und Leistung gerechnet werden, steht unter [Statistiken: Details](Statistiken-Details).

⬅️ Zurück zu [Mannschaftskämpfe](Mannschaftskaempfe)
