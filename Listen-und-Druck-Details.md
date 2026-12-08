# Listen und Druck: Details

Diese Seite ergänzt [Listen und Druck](Listen-und-Druck) für alle, die genauer wissen wollen, wie die App rechnet.

## Fünf Dokumente

| Dokument | Inhalt | Format |
|---|---|---|
| Mitgliederliste | Kontaktdaten | A4 hoch |
| Interne Liste | zusätzlich Daten, Alter und Vereinszugehörigkeit | A4 quer |
| Vereinsstatistik | Kennzahlen, Altersstruktur, Jubiläen | A4 hoch |
| Paket zur Versammlung | alles in einem PDF, mit Deckblatt und Ehrungsliste | hoch und quer gemischt |
| Mannschaftsbericht | je Mannschaft eine Seite mit Ergebnissen und Tabelle | A4 hoch |

## Spalten der beiden Mitgliederlisten

| Spalte | Mitgliederliste | Interne Liste | Inhalt |
|---|---|---|---|
| Status | ✓ | ✓ | Status des Mitglieds |
| Anonym | – | ✓ | 1 oder 0 |
| Pass-Nr. | ✓ | ✓ | Mitgliedsnummer, sonst „---“ |
| Name | ✓ | ✓ | „Nachname, Vorname“ |
| Geburtsdatum, Eintritt, Austritt, Wiedereintritt, Wiederaustritt | – | ✓ | Datum |
| Funktion | ✓ | ✓ | jede Funktion in einer eigenen Zeile |
| Aktiv in Mannsch. | ✓ | ✓ | Zahl der Spiele und Zeitraum, etwa „12 Spiele“ und darunter „2018-2025“ |
| Aktuelle DWZ | ✓ | ✓ | DWZ mit Index, etwa „1612 – 45“, sonst „-“ |
| Adresse | ✓ | ✓ | Straße, PLZ und Ort |
| Rufnummern | ✓ | ✓ | Festnetz und Mobil |
| E-Mail-Adresse | ✓ | ✓ | E-Mail |
| Alter | – | ✓ | volle Jahre |
| Vereinszugehörigkeit | – | ✓ | Jahre im Verein |

„Aktiv in Mannsch.“ zählt die gespeicherten Einzelergebnisse aus [Mannschaftskämpfen](Mannschaftskaempfe). Die App ordnet sie über den Namen zu. In der Überschrift steht, ab welchem Jahr Ergebnisse vorliegen.

Die Vereinszugehörigkeit rechnet in Kalenderjahren. Eine Unterbrechung zwischen Austritt und Wiedereintritt zieht die App ab. Bei abgemeldeten Mitgliedern bleiben Alter und Vereinszugehörigkeit leer.

## Der Farbpunkt in der internen Liste

Bei aktiven Mitgliedern mit Mannschaftseinsätzen zeigt ein Punkt, wie lange der letzte Einsatz her ist:

| Farbe | Letzter Mannschaftskampf |
|---|---|
| Grün | in den letzten 5 Jahren |
| Orange | vor 6 bis 10 Jahren |
| Rot | vor mehr als 10 Jahren |

## Auswahl und Sortierung

- **Status:** Häkchen für jeden Status. Voreingestellt sind Aktiv und Passiv.
- **Spalten:** Jede Spalte lässt sich einzeln abwählen. Die Auswahl gilt für Bildschirm, PDF, Druck und Export.
- **Sortierung:** immer alphabetisch nach „Nachname, Vorname“.
- **Anonym:** Adresse und Rufnummern bleiben leer. Die E-Mail-Adresse steht trotzdem in der Liste.

Status und Spalten gelten auch für das Paket zur Versammlung. Die Vereinsstatistik rechnet immer mit den aktuellen Mitgliedern, unabhängig von der Status-Auswahl.

## Vereinsstatistik

Die Statistik enthält Gründungsdatum, Mitgliederzahl (gesamt, aktiv, passiv), Durchschnittsalter, ältestes und jüngstes Mitglied, durchschnittliche und längste Vereinszugehörigkeit sowie Zu- und Abgänge im laufenden Jahr.

Dazu kommen ein Balkendiagramm der Altersstruktur in neun Gruppen (0–10 bis über 80 Jahre) und vier Jubiläumstabellen: runde Geburtstage und lange Mitgliedschaften, jeweils im aktuellen und im nächsten Jahr.

## Paket zur Versammlung

Ein Deckblatt mit dem Titel, voreingestellt „Jahreshauptversammlung“ und das laufende Jahr. Danach Anlage 1 (Mitgliederliste), Anlage 2 (interne Liste), Anlage 3 (Vereinsstatistik) und die Ehrungsliste des Jahres. Die Ehrungsliste nennt Name, Anlass und Datum und hat eine leere Spalte „Urkunde überreicht“ zum Abhaken.

## Mannschaftsbericht

Der Bericht nutzt die gespeicherten [Spielpläne](Spielplaene). Je Mannschaft: letzter Kampf mit Brettern und DWZ, die übrigen Ergebnisse dieser Runde, die Tabelle der Liga und die nächsten Spiele. Du wählst eine Mannschaft oder alle.

## Was in welchem Format steckt

| Format | Inhalt |
|---|---|
| PDF | das Dokument wie am Bildschirm, mit Fußzeile „Verein · Titel · Stand“ und Seitenzahl; das Paket ohne Fußzeile |
| Drucken | dasselbe Dokument direkt an den Drucker |
| Excel | Listen: ein Blatt „Mitglieder“ mit den gewählten Spalten. Statistik: Blätter „Vereinsstatistik“, „Altersstruktur“, „Jubiläen“. Paket: beide Listen plus diese drei Blätter |
| CSV | nur das erste Blatt der Excel-Datei, mit Semikolon getrennt, in UTF-8 |

Den Mannschaftsbericht gibt es nur als PDF und auf Papier. Das Vereinslogo erscheint im Kopf, sobald eins in den Einstellungen hinterlegt ist. Der Stand nennt Datum und Uhrzeit der Erstellung.

Die App schlägt passende Dateinamen vor, etwa „Anlage 1 - Aktuelle Mitgliederliste mit Kontaktdaten - SC Musterstadt“.

⬅️ Zurück zu [Listen und Druck](Listen-und-Druck)
