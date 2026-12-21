# Benachrichtigungen zum Spieltag: Details

Diese Seite ergänzt [Benachrichtigungen zum Spieltag](Benachrichtigungen) für alle, die genauer wissen wollen, wie die App rechnet.

## Der Zeitplan

Alle Uhrzeiten gelten in **deutscher Zeit**, egal wo der Sync-Dienst läuft. Er schaut jede Minute nach, was fällig ist.

| Was | Wann |
|---|---|
| Tageslauf (alles wie **Aktualisieren**) | einmal ab 5 Uhr und einmal ab 23 Uhr; war der Dienst aus, holt er den Lauf am selben Tag nach |
| Spieltag | ab Spielbeginn alle 5 Minuten bis Mitternacht |
| Nachlauf | die drei Tage danach stündlich, von 8 Uhr bis kurz vor 22 Uhr |

- **Spielbeginn** ist die früheste Uhrzeit der Begegnungen dieser Liga an dem Tag. Steht keine Uhrzeit dabei, beginnt er um 9 Uhr.
- Am Spieltag liest er nur die Seite der Liga. Fehlt dort eine Begegnung, holt er den ganzen Spielplan der Liga.
- Ist der Spieltag komplett, hört das Nachschauen für diese Liga auf. Nach dem dritten Nachlauftag hört es auch ohne Ergebnis auf, ohne Nachricht.

## Welche Begegnungen zählen

Sobald ein Tag beginnt, merkt sich der Dienst je Liga die Begegnungen, die an diesem Tag angesetzt sind. Nur diese zählen. Dazu den Tabellenplatz eurer Mannschaft, wie er in dem Moment in euren Daten steht.

**Komplett** ist der Spieltag, wenn alle gemerkten Begegnungen, die noch an diesem Tag stehen, ein Ergebnis haben.

- **Spielfrei** braucht kein Ergebnis.
- **Verlegt** ist eine Begegnung, deren Datum sich geändert hat. Sie zählt nicht mit; die Nachricht nennt sie.
- Eine Begegnung, die erst später auf diesen Tag gelegt wird, zählt nicht mit.
- Sind alle Begegnungen verlegt, gibt es keine Nachricht.
- War beim Merken schon alles gemeldet, etwa weil der Dienst erst abends startete, gibt es keine Nachricht.

## „Spieltag komplett“

**Titel:** Liga, Runde und „komplett“, etwa *Bezirksliga Musterland · Runde 5 komplett*. Spielen an dem Tag zwei Runden, steht „Runde 5/6“, ohne Rundennummer „Spieltag“.

**Text:** euer Ergebnis, der Tabellenplatz, dann verlegte Spiele.

- Euer Ergebnis: *4,5:3,5 gegen SK Neudorf 1.* Ist eure Begegnung dieser Runde auf einen anderen Tag verlegt, steht *Euer Spiel ist verlegt.*; habt ihr in der Runde gar kein Spiel, *Spielfrei.*
- Verlegte Spiele: *1 Spiel verlegt.* bzw. *2 Spiele verlegt.*; ist euer eigenes darunter, zählt es nicht noch einmal (*1 weiteres Spiel verlegt.*).

Den Platz vergleicht der Dienst mit dem gemerkten Platz vor dem Spieltag:

| Platz | Text |
|---|---|
| vorher 4, jetzt 3 | Ein Platz nach oben – jetzt Platz 3! |
| vorher 5, jetzt 3 | 2 Plätze nach oben – jetzt Platz 3! |
| vorher 3, jetzt 3 | Weiter auf Platz 3. |
| vorher 3, jetzt 4 | Jetzt Platz 4 (1 Platz runter). |
| vorher unbekannt | Jetzt Platz 3. |

## „Unser Ergebnis“

Sobald bei einer eigenen, gemerkten Begegnung ein Endstand steht, holt der Dienst den Spielbericht und schickt die Nachricht.

- **Titel:** *2. Mannschaft 4,5:3,5 gegen SK Neudorf 1*
- **Text:** *Sieg!*, *Unentschieden.* oder *Niederlage.*, dazu die Bretter aus eurer Sicht: *3 Siege, 3 Remis, 2 Niederlagen*. Kampflose Partien zählen als Sieg oder Niederlage.
- Ist der Spielbericht noch nicht lesbar, steht *Spielbericht folgt.*
- Die Einzelergebnisse dieser Begegnung übernimmt der Dienst gleich in eure Daten.
- Ändert sich der Endstand, kommt die Nachricht noch einmal mit *Korrigiert:* vor dem Titel: während der Spieltag beobachtet wird sofort, danach beim nächsten Tageslauf (um 5 oder 23 Uhr), bis 7 Tage nach dem Spieltag.
- Ein Endstand, der beim Merken des Tages schon da war, löst keine Nachricht aus.

<!-- app: ergebnisse.bearbeiten -->
## Abweichende Ergebnisse

- Abweichungen erkennt **nur der Tageslauf** um 5 und 23 Uhr. Am Spieltag übernimmt der Dienst nur neue Ergebnisse.
- Die Nachricht geht nur an Geräte von Nutzern mit dem Recht **Ergebnisse eintragen**.
- Sie zählt nur **neue** Abweichungen: *Ergebnisse weichen vom Verband ab* – *2 Einzelergebnisse prüfen – in der App bei den Spielplänen.*
- Eine verworfene Abweichung meldet der Dienst nicht wieder. Ändert der Verband das Ergebnis noch einmal, ist das eine neue Abweichung.

## Wer die Nachricht bekommt

- Jedes Gerät meldet dem Dienst seine Schalter selbst.
- **iPhone und iPad** bekommen eine Push-Nachricht über Apple, **Android-Handys** über Google, auch wenn die App zu ist.
- **Mac und Windows** bekommen sie nur, solange die App läuft und mit dem Dienst verbunden ist. Was in der Zwischenzeit kam, wird nicht nachgeliefert.
- Der ganze Ablauf läuft nur für Vereine aus Landesverbänden, deren Ergebnisdienst die App kennt, und nur, solange **Spielpläne automatisch abrufen** an ist.

⬅️ Zurück zu [Benachrichtigungen zum Spieltag](Benachrichtigungen)
