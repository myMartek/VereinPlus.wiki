# Nächstes Spiel: Details

Diese Seite ergänzt [Nächstes Spiel](Naechstes-Spiel) für alle, die genauer wissen wollen, wie die App rechnet.

Desktop, iPhone, iPad und Android rechnen hier mit denselben Regeln.

## Welche Spiele für dich zählen

Ein Spiel steht an, wenn eine eigene Mannschaft spielt, es noch kein Ergebnis hat und das Datum heute oder später ist. Spiele ohne Datum zählen auch. Runden mit „spielfrei“ fallen weg.

- **Mit „Ich bin“** siehst du die Spiele deiner Stammmannschaft und dazu jedes Spiel, für das du im Planer zugesagt hast.
- **Ohne „Ich bin“** siehst du alle kommenden Spiele aller eigenen Mannschaften.
- **Stammmannschaft** ist dein Platz in der Mannschaftsmeldung beim Verband. Ohne Meldung leitet die App ihn aus den Ergebnissen ab, genau wie im [Planer](Spielplaene-Details#woher-dein-platz-kommt).

Sortiert wird nach Datum, dann Uhrzeit, dann Mannschaftsnummer. Spiele ohne Datum stehen hinten. Das erste in dieser Liste ist dein nächstes Spiel.

## So entsteht „Mein Brett“

Die App nimmt die erste Quelle, die etwas weiß:

| Reihenfolge | Quelle | Anzeige |
|---|---|---|
| 1 | Selbst eingetragen unter „Ich spiele an Brett …“ | Brett 3 |
| 2 | Dein Platz in der vorgeschlagenen Aufstellung des Planers | Brett 3 |
| 3 | Dein Rang in der Meldung dieser Mannschaft | Voraussichtlich Brett 4 (Schätzung) |
| – | nichts davon | Brett unbekannt |

Zu Stufe 2: Die vorgeschlagene Aufstellung rückt auf. Sagt Brett 2 ab, sitzt du statt an Brett 3 an Brett 2.

Zu Stufe 3: Die Schätzung gibt es nur, wenn du nicht abgesagt hast, in genau dieser Mannschaft stehst und dein Rang nicht über der Brettzahl liegt.

Die **Brettzahl** kommt aus der Planung des Spieltags. Ohne Planung nimmt die App das höchste Brett in den Spielberichten der Liga, sonst das höchste Brett der Mannschaft in der letzten Saison, sonst 8.

## Deine Farbe

Die Gastmannschaft hat an den ungeraden Brettern Weiß, die Heimmannschaft an den geraden.

| Brett | Heimspiel | Auswärtsspiel |
|---|---|---|
| 1, 3, 5, 7 | Schwarz | Weiß |
| 2, 4, 6, 8 | Weiß | Schwarz |

Dein Gegner hat die andere Farbe. Ohne bekanntes Brett zeigt die App keine Farbe.

## Wie der voraussichtliche Gegner geschätzt wird

Grundlage sind die Spielberichte der Liga in dieser Saison, und zwar nur die der gegnerischen Mannschaft. Kampflose Bretter und Bretter ohne Ergebnis zählen nicht.

1. Für jeden Spieler des Gegners zählt die App Einsätze und Punkte. Sie merkt sich seine DWZ aus dem neuesten Bericht und sein häufigstes Brett (bei Gleichstand das niedrigere).
2. In die Aufstellung kommen die Spieler mit den meisten Einsätzen, so viele, wie es Bretter gibt.
3. Diese Spieler werden nach ihrem häufigsten Brett geordnet und auf Brett 1, 2, 3 … verteilt. Bei gleichem Brett steht die höhere DWZ vorn.
4. Bleiben Bretter frei, etwa am Saisonanfang, rücken die bestplatzierten noch fehlenden Spieler aus der Mannschaftsmeldung des Gegners nach.

Gezeigt werden der Spieler an deinem Brett und je einer darüber und darunter.

**Beispiel:** Der SK Neudorf 2 hat bisher fünf Spieler eingesetzt, gespielt wird an vier Brettern. Bernd Probe saß dreimal an Brett 1, Lisa Muster zweimal an Brett 2 und einmal an Brett 3. Zwei weitere Spieler waren je zweimal dabei, der fünfte nur einmal. Er fällt heraus. Die vier anderen stehen nach ihrem häufigsten Brett an Brett 1 bis 4.

**DWZ** kommt aus dem Spielbericht, sonst aus dem Partiendienst. **Elo, Titel, FIDE-ID und die Zahl bekannter Partien** kommen nur mit Synchronisierung aus dem Partiendienst. Die App sucht den Spieler dort über den Namen, beschränkt auf den Verein des Gegners.

## Gegner selbst wählen

Die Auswahl steht in drei Gruppen. Jeder Name kommt nur einmal vor.

| Gruppe | Wer | Reihenfolge |
|---|---|---|
| Gemeldet | Mannschaftsmeldung der gegnerischen Mannschaft | nach gemeldetem Rang |
| Eingesetzt | diese Saison für sie gespielt, aber nicht gemeldet | nach Einsätzen, dann DWZ |
| Verein | übrige bekannte Spieler des Vereins | nach Einsätzen, dann DWZ |

Die Gruppe „Verein“ sammelt Spieler aus dem Partiendienst und aus Spielberichten anderer Mannschaften desselben Vereins. Wählst du jemanden, ersetzt er die Schätzung an deinem Brett. Seine Punkte stammen aus dieser Liga, sonst aus allen bekannten Spielberichten seines Vereins.

## Tabellenplatz

Der Platz von Gegner und eigener Mannschaft steht so in der Ligatabelle des Verbands. Die App rechnet ihn nicht selbst.

⬅️ Zurück zu [Nächstes Spiel](Naechstes-Spiel)
