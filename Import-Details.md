# Import: Details

Diese Seite ergänzt [Import](Import) für alle, die genauer wissen wollen, wie die App rechnet.

## Welche Dateien gehen

| Format | Was die App macht |
|---|---|
| Excel (.xlsx, .xlsm, .xls) | liest alle Tabellenblätter und schlägt das Blatt mit den meisten bekannten Spaltennamen vor |
| CSV oder Text (.csv, .txt) | erkennt das Trennzeichen (Semikolon, Komma, Tabulator oder senkrechter Strich) an der ersten Zeile |

Textdateien liest die App als UTF-8. Klappt das nicht, nimmt sie die ältere Windows-Kodierung, wie sie viele Verbandsexporte nutzen. Umlaute kommen so in beiden Fällen richtig an.

## Kopfzeile und Spalten

Die App sucht die Kopfzeile selbst: Unter den ersten 20 Zeilen nimmt sie die mit den meisten bekannten Spaltennamen. Stimmt das nicht, stellst du die Zeile von Hand ein.

Beim Vergleich der Überschriften zählen Groß- und Kleinschreibung, Leerzeichen und Satzzeichen nicht. „Geb.-Datum“ passt also zu „gebdatum“, „E-Mail“ zu „email“.

| Feld in der App | Erkannte Überschriften (Auswahl) |
|---|---|
| Mitgliedsnummer | Mitgliedsnummer, Mitgliedernummer, Pass-Nr., Passnummer, Mitglieds-Nr., Mgl-Nr. |
| Nachname, Vorname | Nachname, Familienname, Vorname |
| Geburtsdatum | Geburtsdatum, Geb.-Datum, Geburtstag |
| Straße, PLZ, Ort | Straße, Adresse, Anschrift, PLZ, Postleitzahl, Ort, Stadt, Wohnort |
| Telefon, Mobil | Telefon, Festnetz, Tel. privat, Mobil, Handy, Mobiltelefon, Tel. mobil |
| E-Mail | E-Mail, E-Mail-Adresse, Mail |
| Eintritt, Austritt | Eintrittsdatum, Eintritt, Austrittsdatum, Austritt, Wiedereintritt, Wiederaustritt |
| Funktion | Funktion, Amt |
| Notizen | Notizen, Bemerkung, Bemerkungen |

Dazu kommen Status, Anonym, Geburtsname, Geburtsort, Geschlecht, Nation, Land, Telefon (geschäftlich), FIDE-ID und die Spielgenehmigung.

Jedes Feld kommt aus höchstens einer Spalte. Ordnest du ein Feld einer anderen Spalte zu, verliert die bisherige es. Ohne Spalte für „Nachname“ geht es nicht weiter.

DWZ, Index, Elo und FIDE-Titel lassen sich nicht importieren. Die kommen nur über die [DWZ](DWZ)-Liste.

## Wie die App Werte liest

- **Datum:** Excel-Datumswerte, „2026-03-14“, „14.03.2026“ und „14.3.26“. Zweistellige Jahre bis zum aktuellen Jahr gelten als 20xx, sonst als 19xx.
- **Status:** nur Aktiv, Passiv, Anmelden, Abmelden oder Abgemeldet. Alles andere ergibt eine Warnung.
- **Anonym:** „ja“, „j“, „x“, „1“, „wahr“ oder „true“ heißt ja, alles andere nein.
- **PLZ:** Vierstellige Zahlen bekommen eine führende Null, aus „1234“ wird „01234“.
- **E-Mail:** Leerzeichen fallen weg.
- **Funktion:** Mehrere Funktionen dürfen durch Komma, Semikolon, Schrägstrich oder Zeilenumbruch getrennt sein. „Kassenwart/in“ bleibt eine Funktion. Neue Funktionen kommen in die Auswahlliste.

Ist ein Wert nicht lesbar, steht in der Vorschau etwa „Geburtsdatum: „31.02.2026“ nicht lesbar“. Das Feld bleibt dann unberührt.

## So findet die App das vorhandene Mitglied

1. **Mitgliedsnummer:** Gleiche Nummer (führende Nullen zählen nicht) und gleicher Nachname.
2. **Name:** Gleicher Nachname und Vorname, verglichen wie bei den Überschriften.
3. Steht in der Zeile ein Geburtsdatum, muss es passen. Passt keins, nimmt die App ein namensgleiches Mitglied ohne Geburtsdatum. Gibt es keins, wird die Zeile ein neues Mitglied.

Beispiel: In SC Musterstadt gibt es zwei Mitglieder „Jonas Beispiel“, Vater und Sohn. Mit Geburtsdatum in der Datei landet jede Zeile beim Richtigen.

## Was als Änderung zählt

- Leere Zellen ändern nie etwas. Der Import löscht also keine Werte.
- Gleiche Werte (auch mit Leerzeichen am Rand) zählen nicht als Änderung.
- **Werte aktualisieren** ersetzt abweichende Werte.
- **Nur leere Felder ergänzen** füllt nur Felder, die beim Mitglied noch leer sind.

## Was die Vorschau zeigt

| Aktion | Bedeutung | Vorausgewählt |
|---|---|---|
| neu | kein passendes Mitglied gefunden | ja |
| Ergänzung | füllt nur bisher leere Felder | ja |
| Änderung | ersetzt mindestens einen vorhandenen Wert, der alte steht durchgestrichen davor | ja |
| unverändert | nichts zu tun | – |
| Fehler | Vorname ohne Nachname | – |

Zeilen mit Warnung beim Status sind nicht vorausgewählt. Zeilen ganz ohne Namen lässt die App weg, das sind meist Leer- oder Summenzeilen. Die Spalte „Zeile“ nennt die Zeilennummer in der Datei. „Alle auswählen“ und „Keine“ wirken auf die gerade gefilterte Ansicht.

Neue Mitglieder ohne Status in der Datei bekommen den Status, den du unter „Status neuer Mitglieder“ wählst.

## Doppelte Zeilen

Die App prüft jede Zeile einzeln gegen die vorhandenen Mitglieder, nicht gegen andere Zeilen der Datei. Steht eine neue Person zweimal in der Datei, entstehen zwei Mitglieder. Nimm dann eine der Zeilen heraus.

## Was außerdem in der Datei stecken kann

- **Einzelergebnisse aus Mannschaftskämpfen:** Die App bietet an, sie zu übernehmen. Sie ersetzen dann alle vorhandenen.
- **Gründungsdatum:** Steht auf einem Blatt „Gründung:“ mit Datum daneben, kann die App es in die Einstellungen übernehmen.

⬅️ Zurück zu [Import](Import)
