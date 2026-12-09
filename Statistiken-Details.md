# Statistiken: Details

Diese Seite ergänzt [Statistiken](Statistiken) für alle, die genauer wissen wollen, wie die App rechnet.

Grundlage sind die Einzelergebnisse unter [Mannschaftskämpfe](Mannschaftskaempfe). Spieler erkennt die App am Namen. Groß- und Kleinschreibung, Leerzeichen und Satzzeichen zählen dabei nicht, „ä“ und „ae“ gelten als gleich.

## Was zählt

| Ergebnis | zählt als |
|---|---|
| 1 Punkt | Sieg |
| ½ Punkt | Remis |
| 0 Punkte | Niederlage |
| kein Ergebnis eingetragen | Niederlage mit 0 Punkten |

- **Kampflose Partien** übernimmt die App beim Abruf vom Verband nicht. Sie kommen in keiner Statistik vor. Trägst du eine von Hand ein, zählt sie wie jede andere Partie.
- **Quote** = Punkte geteilt durch Partien, in Prozent. Alle Partien zählen.
- **Ø Gegner** ist der Schnitt der Gegner-DWZ, nur aus Partien mit bekannter Gegner-DWZ.
- **Bekannt** ist eine Gegner-DWZ zwischen 300 und 3000. Leer, 0 oder unplausibel heißt unbekannt.

## Die Leistung

Die Leistung rechnet nur mit Partien, deren Gegner-DWZ bekannt ist:

Leistung = Ø Gegner-DWZ + Zuschlag(Punkte ÷ Partien)

Der Zuschlag stammt aus der FIDE-Tabelle für Wertungsdifferenzen. Zwischen zwei ganzen Prozentwerten rechnet die App linear weiter. Unter 50 % ist der Zuschlag negativ.

| Erfolg | Zuschlag |
|---|---|
| 0 % | −800 |
| 25 % | −193 |
| 50 % | ±0 |
| 60 % | +72 |
| 70 % | +149 |
| 75 % | +193 |
| 100 % | +800 |

**Beispiel:** Anna Beispiel vom SC Musterstadt holt 3,5 aus 5 gegen Gegner mit im Schnitt 1650. Das sind 70 %, also +149. Ihre Leistung ist 1799.

### Berechnet ab und ausgegraut unter

Beide Schwellen stellst du unter *Einstellungen → Leistungszahl* ein. Gezählt werden Partien mit bekannter Gegner-DWZ.

| Partien mit bekannter Gegner-DWZ | Anzeige |
|---|---|
| weniger als „Berechnet ab“ | „–“, keine Leistung |
| ab „Berechnet ab“, aber weniger als „Ausgegraut unter“ | Leistung in Grau |
| sonst | Leistung normal |

Vorgabe ist für beide 3, also keine graue Stufe. Erlaubt sind Werte von 1 bis 99.

Steht statt der Leistung ein „–“, zeigt die Maus darüber, wie viele gewertete Partien noch fehlen. Unter der Rangliste steht, bei wie vielen Spielern es noch nicht reicht.

## Ranglisten

- **Saison:** alle Partien der gewählten Saison. Vorsortiert nach Leistung. **+/− DWZ** ist die Leistung minus die aktuelle DWZ des Mitglieds.
- **Ewige Rangliste:** alle Partien aller Spielzeiten. Vorsortiert nach Punkten. **+/− Saison** ist die Gesamtleistung minus die Leistung ohne die laufende Saison. So siehst du, ob die laufende Saison den Schnitt hebt.
- Sortierst du nach einer Spalte, stehen leere Werte immer unten. Bei Gleichstand entscheiden die Punkte.
- **Nur aktuelle Mitglieder** zeigt aktive und passive Mitglieder. **Ab … Spielen** wirkt in allen Spieleransichten außer der Saison.

## Ligavergleich

„Ganze Liga zeigen“ nimmt statt eurer Einzelergebnisse die Spielberichte aller Mannschaften der gewählten Liga. Gerechnet wird genauso wie oben. Kampflose Partien und Bretter ohne Ergebnis fehlen auch hier. Ein Spieler steht je Mannschaft einmal. Hat er für zwei Mannschaften der Liga gespielt, steht er zweimal. Seine DWZ ist die aus seinem neuesten Spielbericht, +/− DWZ rechnet damit.

## Mannschaften, Spielzeiten, Einsätze

- **Mannschaften:** Bilanz je Mannschaft und Saison, mit der Zahl verschiedener Spieler. Das Diagramm zeigt Leistung, Ø Gegner oder Quote für die ersten vier Mannschaften.
- **Spielzeiten:** je Spieler Partien und Punkte pro Saison. Auch Jahre ohne Ergebnisse stehen als Spalte dazwischen.
- **Einsätze:** je Spieler, wie oft an welchem Brett und in welcher Mannschaft.
- **Spielerstatistik:** dieselben Zahlen je Saison, je Brett und je Mannschaft.

## Rekorde

Jede Liste zeigt die besten fünf. Bei Gleichstand entscheidet der Name.

| Rekord | Bedingung |
|---|---|
| Meiste Einsätze, Punkte, Spielzeiten | keine |
| Beste Quote | ab 30 Partien |
| Beste Leistung | ab 30 Partien mit bekannter Gegner-DWZ |
| Meiste Punkte in einer Saison | keine |
| Beste Saison nach Leistung | ab 5 Partien in der Saison und mit Leistung |
| Saison ohne Punktverlust | alle Partien gewonnen, ab 4 Partien |
| Längste Siegesserie | ab 2 Siegen in Folge |
| Längste Serie ohne Niederlage | Sieg oder Remis, ab 2 Partien in Folge |

Für die Serien zählen nur Partien mit bekanntem Spieltag, nach Datum geordnet. Den Spieltag trägt der Abruf beim Verband nach.

⬅️ Zurück zu [Statistiken](Statistiken)
