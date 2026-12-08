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

## Liste der eigenen Termine

- Die Liste zeigt nur eigene Termine, keine Spiele, Geburtstage oder Jubiläen.
- **Kommende** sind alle Termine ab heute. Eine wöchentliche Reihe zählt dazu, solange ihr letzter Tag nicht vorbei ist; sie steht als eine Zeile mit „ab …“ und „jede Woche bis …“.
- **Vergangene** stehen mit dem jüngsten zuerst, **Alle** nach Datum.
- Die Suche findet Titel, Ort, Notiz und Datum (etwa „14.01.“). Groß- und Kleinschreibung zählen nicht.
- Ein Klick auf eine Zeile öffnet den Termin zum Bearbeiten.
- Der Haken in der Kopfzeile wählt alle gezeigten Termine. „Löschen…“ fragt nach und nennt die ersten Termine beim Namen.
- Vor dem Löschen mehrerer Termine legt die App den Stand von vorher im Datenordner unter „backups“ ab (Datei „termine-…-loeschen.json“).
- Bearbeiten und Löschen gehen nur mit dem Recht, den Kalender zu bearbeiten.

## Reihenfolge und Anzeige

- Die Woche beginnt am Montag.
- Einträge eines Tages stehen nach Uhrzeit. Ganztägige kommen nach denen mit Uhrzeit, bei Gleichstand entscheidet der Titel.
- Ein Tag im Raster zeigt höchstens vier Einträge, der Rest steht als „+2 weitere“ darunter. Die Liste rechts zeigt alle Einträge des Monats.

## Export als Kalenderdatei

- **Zeitraum:** ein Jahr ab dem Ersten des gezeigten Monats. Zeigst du den März 2026, reicht die Datei bis zum 1. März 2027.
- **Inhalt:** nur die Arten mit Haken.
- **Format:** iCalendar (ics). Der Dateiname lautet „Kalender“ mit dem Vereinsnamen, etwa „Kalender SC Musterstadt.ics“.
- **Dauer:** Ein Spiel mit Uhrzeit dauert vier Stunden, ein Termin mit Uhrzeit zwei. Das Ende rutscht nie in den nächsten Tag. Geburtstage, Jubiläen und Einträge ohne Uhrzeit sind ganztägig.
- **Uhrzeit:** Zeiten gelten als Ortszeit, ohne Zeitzone.
- **Wiedererkennen:** Jeder Eintrag behält bei jedem Export dieselbe Kennung. Importierst du die Datei später erneut, kann dein Kalender die Einträge zuordnen, statt sie doppelt anzulegen.

## Abgleich mit dem Kalender des Handys

- Die App legt einen eigenen Kalender an: auf dem iPhone wenn möglich in iCloud, unter Android unter einem eigenen Konto „Verein+“ nur auf dem Handy. Andere Kalender und Termine fasst sie nie an.
- Der Abgleich geht nur in eine Richtung: von der App in den Kalender.
- **Zeitraum:** ab einem Monat vor heute bis zwölf Monate nach heute.
- **Arten:** einzeln wählbar. Am Anfang sind Spiele und Termine eingeschaltet.
- Die Einstellungen gelten je Gerät.
- **Wann:** bei jeder Änderung, beim Start der App und beim Zurückkehren in die App; im Hintergrund nicht.

Beispiel: Der SC Musterstadt trägt den Vereinsabend jeden Freitag um 19:30 Uhr ein, „Bis“ bleibt leer. Im Kalender erscheint er ein Jahr lang an jedem Freitag. In der Kalenderdatei geht jeder Abend von 19:30 bis 21:30 Uhr.

⬅️ Zurück zu [Kalender](Kalender)
