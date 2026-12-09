# Kalender: Details

Diese Seite ergänzt [Kalender](Kalender) für alle, die genauer wissen wollen, wie die App rechnet.

## Die vier Arten

Über die Haken oben blendest du jede Art ein oder aus: Spiele, Termine, Geburtstage, Jubiläen. Die Auswahl gilt auch für den Export.

| Art | Was erscheint |
|---|---|
| Spiele | jeder Spieltag einer eigenen Mannschaft aus dem geladenen Spielplan, der ein Datum hat |
| Termine | eigene Termine, einmalig oder wöchentlich |
| Geburtstage | jeder Geburtstag, nicht nur runde |
| Jubiläen | Vereinsjubiläen am Jahrestag des Eintritts |

## Spiele

- Spiele gegen „spielfrei“ fehlen.
- Der Titel lautet „Heim – Gast“. Darunter stehen Liga, Runde, Heim- oder Auswärtsspiel und, sobald bekannt, das Ergebnis.
- Ohne geladenen Spielplan gibt es keine Spiele. Ein Klick auf ein Spiel führt zu den [Spielplänen](Spielplaene).

## Geburtstage

- Es zählen alle Mitglieder außer „abmelden“ und „abgemeldet“.
- Neben dem Namen steht „wird …“ mit dem Alter, das an diesem Tag erreicht wird.
- Wer am 29. Februar geboren ist, steht in Jahren ohne Schalttag am 28. Februar.

## Jubiläen

Der Kalender zählt Vereinsjubiläen genauso wie die [Ehrungen](Ehrungen-Details):

- Es zählen nur Mitglieder mit dem Status **aktiv** oder **passiv**.
- Ein Jubiläum gibt es bei 10, 20, 25, 30, 40, 50, 60, 70, 75 und 80 Jahren, gerechnet nach Kalenderjahren.
- Nach einer **Unterbrechung** zählen die Jahre bis zum Austritt plus die Jahre seit dem Wiedereintritt.
- Bei Austritt ohne Wiedereintritt oder ohne Eintrittsdatum gibt es kein Jubiläum.
- Der Eintrag steht am Jahrestag des Eintritts, nach einer Unterbrechung am Jahrestag des Wiedereintritts.

## Eigene Termine

- Ohne Uhrzeit gilt ein Termin als ganztägig.
- **Jede Woche** wiederholt einen Termin im Abstand von sieben Tagen bis zum Datum unter „Bis“. Ist „Bis“ leer, endet die Reihe ein Jahr nach dem ersten Termin.
- Ein Klick auf einen Termin öffnet ihn zum Bearbeiten. Ein Doppelklick auf einen Tag legt dort einen neuen an. Beides geht nur mit dem Recht, den Kalender zu bearbeiten.

## Die Liste

- Die Liste zeigt alle Einträge des gewählten **Jahres**, nach Monaten geordnet: Spiele, eigene Termine, Geburtstage und Jubiläen, je nachdem, welche Arten eingeblendet sind. Neben dem Jahr steht die Zahl der Einträge.
- Zur Auswahl steht jedes Jahr vom frühesten bis zum spätesten Termin oder Spiel, dazu immer das laufende. Im laufenden Jahr springt die Liste zum ersten Eintrag ab heute, heutige Einträge sind hervorgehoben.
- Eine wöchentliche Reihe steht mit jedem einzelnen Tag in der Liste, darunter „jede Woche bis …“.
- Die Suche findet Titel, die Zeile darunter (bei Terminen die Notiz, bei Spielen die Liga, bei Geburtstagen etwa „wird 50“), Ort und Datum (etwa „14.01.“). Groß- und Kleinschreibung zählen nicht.
- Ein Klick auf einen eigenen Termin öffnet ihn zum Bearbeiten, ein Spieltag führt zu den Spielplänen.
- Nur eigene Termine haben einen Haken. Der Haken in der Kopfzeile wählt alle gezeigten eigenen Termine. „Löschen…“ fragt nach und nennt die ersten Termine beim Namen; bei einer wöchentlichen Reihe geht die ganze Reihe.
- Vor dem Löschen mehrerer Termine legt die App den Stand von vorher im Datenordner unter „backups“ ab (Datei „termine-…-loeschen.json“).
- **Exportieren** in der Liste schreibt genau das gewählte Jahr mit den gewählten Arten in die Kalenderdatei.
- Bearbeiten und Löschen gehen nur mit dem Recht, den Kalender zu bearbeiten.

Auf iPhone, iPad und Android legt **Termin** (+) einen neuen Termin an: im Monat am gewählten Tag, in der Liste ab heute. Langes Drücken auf einen Tag im Monat legt dort einen neuen an, als Ersatz für den Doppelklick am Desktop. Auf dem iPhone wischt man über einen Termin oder drückt lange darauf, um ihn zu bearbeiten oder zu löschen. Unter Android öffnet langes Drücken im Monat ein Menü; in der Liste startet es, wie der Knopf **Auswählen**, die Mehrfachauswahl.

## Reihenfolge und Anzeige

- Die Woche beginnt am Montag.
- Einträge eines Tages stehen nach Uhrzeit. Ganztägige kommen nach denen mit Uhrzeit, bei Gleichstand entscheidet der Titel.
- Ein Tag im Raster zeigt höchstens vier Einträge, der Rest steht als „+2 weitere“ darunter. Die Liste rechts zeigt alle Einträge des Monats.

## Export als Kalenderdatei

- **Zeitraum:** im Monat ein Jahr ab dem Ersten des gezeigten Monats. Zeigst du den März 2026, reicht die Datei bis zum 1. März 2027. In der Liste genau das gewählte Jahr, vom 1. Januar bis zum 31. Dezember.
- **Inhalt:** nur die Arten mit Haken.
- **Format:** iCalendar (ics). Der Dateiname lautet „Kalender“ mit dem Vereinsnamen, etwa „Kalender SC Musterstadt.ics“.
- **Dauer:** Ein Spiel mit Uhrzeit dauert vier Stunden, ein Termin mit Uhrzeit zwei. Das Ende rutscht nie in den nächsten Tag. Geburtstage, Jubiläen und Einträge ohne Uhrzeit sind ganztägig.
- **Uhrzeit:** Zeiten gelten als deutsche Ortszeit (Zeitzone Europe/Berlin, mit Sommerzeit); die Datei nennt die Zeitzone, damit auch Outlook die Zeiten richtig übernimmt.
- **Wiedererkennen:** Jeder Eintrag behält bei jedem Export dieselbe Kennung. Apple- und Google-Kalender ordnen die Einträge beim erneuten Import damit zu. Outlook legt beim erneuten Import dagegen oft doppelte Einträge an; dort importierst du die Datei am besten in einen eigenen Kalender und löschst diesen vor dem nächsten Import.
- **Outlook:** Die Datei hat die Angaben, die Outlook für mehrere Termine braucht. Importieren unter *Datei › Öffnen und exportieren › Importieren/Exportieren › iCalendar-Datei* (klassisches Outlook) oder *Kalender hinzufügen › Aus Datei hochladen* (neues Outlook). Ein Doppelklick auf die Datei öffnet sie in manchen Outlook-Versionen nur als Vorschau.

## Kalender-Abo

- **Link:** je Nutzer einer, beim Sync-Dienst des Vereins, etwa `https://…/kalender/<schlüssel>.ics`. Der Schlüssel ist lang und zufällig; wer ihn nicht kennt, kann den Kalender nicht abrufen. Falsche Schlüssel bremst der Dienst nach einigen Versuchen.
- **Inhalt:** genau das, was der Nutzer in der App sieht. Ohne „Alle Mitgliederdaten sehen“ fehlen Geburtstage und Jubiläen, weil Geburts- und Eintrittsdatum dann nicht übertragen werden. Entzieht ein Admin den Kalender oder endet der Zugang, liefert der Link nichts mehr.
- **Arten:** einzeln wählbar; zu Beginn Spiele und Termine.
- **Zeitraum:** von zwei Monaten vor heute bis gut ein Jahr nach heute; er wandert jeden Tag mit.
- **Aktualisierung:** Die Datei bittet Kalender-Apps, alle drei Stunden nachzusehen. Wie oft sie es tatsächlich tun, bestimmen die Apps; Outlook und Google-Kalender brauchen dafür manchmal mehrere Stunden.
- **Format:** wie bei der Kalenderdatei, mit denselben Kennungen je Eintrag.

## Abgleich mit dem Kalender des Handys

- Die App legt einen eigenen Kalender an: auf dem iPhone wenn möglich in iCloud, unter Android unter einem eigenen Konto „Verein+“ nur auf dem Handy. Andere Kalender und Termine fasst sie nie an.
- Der Abgleich geht nur in eine Richtung: von der App in den Kalender.
- **Zeitraum:** ab einem Monat vor heute bis zwölf Monate nach heute.
- **Arten:** einzeln wählbar. Am Anfang sind Spiele und Termine eingeschaltet.
- Die Einstellungen gelten je Gerät.
- **Wann:** bei jeder Änderung, beim Start der App und beim Zurückkehren in die App; im Hintergrund nicht.

Beispiel: Der SC Musterstadt trägt den Vereinsabend jeden Freitag um 19:30 Uhr ein, „Bis“ bleibt leer. Im Kalender erscheint er ein Jahr lang an jedem Freitag. In der Kalenderdatei geht jeder Abend von 19:30 bis 21:30 Uhr.

⬅️ Zurück zu [Kalender](Kalender)
