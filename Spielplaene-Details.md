# Spielpläne und Planer: Details

Diese Seite ergänzt [Spielpläne und Planer](Spielplaene) für alle, die genauer wissen wollen, wie die App rechnet.

## Was „Aktualisieren“ beim Verband liest

Der Ergebnisdienst hat keine offene Schnittstelle. Die App liest seine öffentlichen Seiten, mit einer kurzen Pause zwischen zwei Abrufen. Welcher Dienst für welchen Verband gilt, steht unter [Ligadaten](Ligadaten). Die Schritte unten beschreiben nuLiga; bei den anderen Diensten ist es ähnlich, nur holt die App selten wechselnde Seiten (Vereinslisten, Mannschaften, Spielstätten) höchstens einmal pro Woche.

1. **Verein:** Suche über die Vereinsnummer aus den Einstellungen. Den Landesverband nimmt die App aus den Einstellungen, sonst aus dem ersten Zeichen der Vereinsnummer.
2. **Ligen:** Aus „Mannschaften und Ligeneinteilung“ kommt je eigene Mannschaft ihre Liga.
3. **Tabelle und Spielplan** je Liga. Der Spielplan kommt aus der Gesamtansicht mit allen Runden, nicht nur den aktuellen.
4. **Mannschaftsmeldungen:** erst die eigenen, dann die der anderen Mannschaften in euren Ligen. Eine Meldung zählt nur, wenn ihre Spielzeit zur Liga passt.
5. **Spielstätten:** von der Vereinsseite jedes Heimvereins und vom eigenen Verein.
6. **Spielberichte aller Mannschaften der Liga**, aber nur, wenn die Ligadaten schon einmal geladen wurden (über „Ligadaten abrufen“ in der Gegner-Vorschau oder im Ligavergleich der [Statistiken](Statistiken)).
7. Zum Schluss prüft die App die laufende Saison auf neue Einzelergebnisse des eigenen Vereins und bietet sie zum Übernehmen an; auf dem Handy erscheint ein Hinweis mit dem Knopf „Zu den Mannschaftskämpfen“. Mehr dazu unter [Mannschaftskämpfe: Details](Mannschaftskaempfe-Details).

Schlägt der Abruf fehl, bleibt der letzte gute Stand stehen. Fehlt nur eine Meldung oder eine Vereinsseite, läuft alles andere normal weiter.

## Einzelheiten beim Lesen

- **Tabelle:** Rang, Mannschaft, Spiele, Mannschaftspunkte und Brettpunkte, so wie der Verband sie führt.
- **Datum:** Stehen mehrere Begegnungen am selben Tag, nennt der Verband das Datum nur einmal. Die App überträgt es auf alle.
- **Spielfrei:** Eine Runde gegen „spielfrei“ zählt nicht als Spiel.
- **Saison:** Sie läuft vom 1. Juli bis zum 30. Juni.
- **Spielort:** Der Spielplan nennt die Nummer der Spielstätte des Heimvereins. Die App sucht sie auf dessen Vereinsseite. Hat der Verein nur eine Spielstätte, gilt diese. Zusätze wie „barrierefrei“ nimmt sie für die Karten aus der Adresse.
- **Spielberichte:** Gewertet wird die DWZ vor der Klammer, also die zur Aufstellung. Kampflose und offene Bretter fallen weg. Ein Bericht gilt als fest, wenn er genehmigt oder älter als drei Wochen ist. Feste Berichte holt die App nicht noch einmal.

## Nächste Spiele und Stand der Zusagen

- Je Mannschaft stehen die nächsten vier Spiele ohne Ergebnis ab heute.
- Bei allen Mannschaften zusammen warnt ein roter Punkt, wenn am selben Tag zwei eigene Mannschaften zu Hause spielen.
- Die Plakette „5/8 zugesagt“ ist grün, sobald es mindestens so viele Zusagen wie Bretter gibt, sonst orange.

## Wie der Planer die Aufstellung vorschlägt

### Wer in der Liste steht

| Gruppe | Wer |
|---|---|
| Stammspieler | hat seinen Platz in dieser Mannschaft |
| Ersatz aus unteren Mannschaften | Platz in einer Mannschaft mit höherer Nummer, oder gemeldeter Ersatz dieser Mannschaft (Rang über der Brettzahl) |
| Weitere aktive Mitglieder | ohne Platz in einer Mannschaft |

Es zählen aktive Mitglieder und laufende Anmeldungen. Spieler höherer Mannschaften erscheinen nicht, sie spielen nicht nach unten aus.

### Woher dein Platz kommt

- **Mit Mannschaftsmeldung:** Dein Brett ist dein gemeldeter Rang. Gibt es Meldungen, zählen nur sie.
- **Ohne Meldung:** Die App leitet den Platz aus den Ergebnissen der laufenden Saison ab: die Mannschaft mit deinen meisten Einsätzen, dort dein häufigstes Brett. Wer in der laufenden Saison noch nicht gespielt hat, bekommt seinen Platz aus der Saison davor.

Innerhalb einer Gruppe gilt: niedrigere Mannschaftsnummer zuerst, dann niedrigeres Brett, dann höhere DWZ, dann der Name.

### Der Vorschlag

In Rangfolge kommen alle, die zugesagt haben, und Stammspieler ohne Antwort. Wer absagt, fällt heraus. Ersatz und weitere Mitglieder rücken erst mit einer Zusage nach. Die ersten so vielen, wie es Bretter gibt, bilden den Vorschlag. Jede Zeile zeigt die Passnummer (Mitgliedsnummer beim Verband) und ob der Spieler **zugesagt** hat oder noch **offen** ist.

**Beispiel** für den SC Musterstadt 2 an vier Brettern:

| Spieler | Gruppe | Antwort | Im Vorschlag |
|---|---|---|---|
| Anna Beispiel | Stamm, Brett 1 | Zusage | Brett 1 |
| Bernd Muster | Stamm, Brett 2 | Absage | – |
| Clara Probe | Stamm, Brett 3 | offen | Brett 2 |
| David Test | Stamm, Brett 4 | Zusage | Brett 3 |
| Eva Ersatz | Ersatz aus der 3. | Zusage | Brett 4 |

- **Brettzahl:** Ohne eigene Angabe das höchste Brett in den Spielberichten der Liga, sonst das höchste Brett der Mannschaft in der letzten Saison, sonst 8. Einstellbar von 1 bis 12.
- **Hinweise:** Fehlen Spieler, sagt die App wie viele. Gibt es mehr Zusagen als Bretter, nennt sie die Überzähligen.
- **Kopieren:** Der Text nennt jedes Brett. Wer noch nicht zugesagt hat, steht mit „(noch offen)“ darin. Dazu kommen die Zahl offener Antworten und die Notiz.
- **Gleichzeitig planen:** Ändern zwei Personen zugleich, führt die App beides zusammen. Deine eigene Änderung geht vor.
- **Festspielregeln** des Verbands prüft die App nicht.

### Gegner-Vorschau

Die erwartete Aufstellung des Gegners entsteht wie unter [Nächstes Spiel: Details](Naechstes-Spiel-Details#wie-der-voraussichtliche-gegner-geschätzt-wird). „Brett für Brett“ stellt sie deinem Vorschlag gegenüber. Der DWZ-Schnitt zählt nur Spieler mit bekannter DWZ. Die Spalte +/− ist deine DWZ minus die des Gegners an diesem Brett.

⬅️ Zurück zu [Spielpläne und Planer](Spielplaene)
