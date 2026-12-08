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

## Termine aus einer PDF

Die App liest den Text der PDF samt seiner Lage auf der Seite, höchstens 30 Seiten und 20 MB. Die Datei verlässt das Gerät nicht.

### Zeilen und Spalten

- Text auf gleicher Höhe ist eine Zeile. Spalten erkennt die App an den senkrechten Lücken, die in den Zeilen mit Datum frei bleiben. Eine Überschrift, die über die ganze Seite läuft, stört dabei nicht.
- Ohne erkennbare Spalten ist jede Zeile ein Termin: Datum, dahinter der Titel.
- Stehen **zwei gleich gebaute Tabellen nebeneinander**, liest die App erst die linke, dann die rechte. „von | bis | Veranstaltung“ bleibt eine Tabelle.

### Was in welcher Spalte steht

| Bedeutung | Erkannte Überschriften (Auswahl) |
|---|---|
| Datum | Datum, Tag, Wann, Termin |
| Uhrzeit | Zeit, Uhrzeit, Beginn |
| Titel | Veranstaltung, Titel, Was, Anlass, Thema, Programm |
| Ort | Ort, Wo, Spielort, Raum, Spiellokal |
| Notiz | Bemerkung, Hinweis, Notiz, Info |

- Das Datum steht in der Spalte, in der die meisten Zeilen ein Datum haben, gleich wie sie heißt.
- Ohne Überschriften entscheidet der Inhalt: nur Uhrzeiten ergeben die Uhrzeit, wenige verschiedene Werte den Ort, der Rest ist Titel und Notiz.
- Datum, Uhrzeit, Titel und Ort kommen aus je einer Spalte. Notizen dürfen aus mehreren kommen.

### Datum und Uhrzeit

- **Datum:** „Donnerstag, 14. Januar 2027“, „14.01.2027“, „14.1.27“, „14.1.“ und „2027-01-14“. Der Wochentag davor zählt nicht.
- **Ohne Jahr** gilt das Jahr aus der Überschrift des Plans, sonst das laufende. Folgt auf Dezember der Januar, beginnt das nächste Jahr.
- **Mehrere Tage** („14.–16. Mai“): Der Termin steht am ersten Tag, das Ende in der Notiz.
- **Monat als Zwischenüberschrift:** Steht „Januar“ allein in einer Zeile und darunter nur „Do 14.“, ergänzt die App Monat und Jahr. Das gilt nur, wenn die Zeilen keine ganzen Daten haben.
- **Uhrzeit:** „19.00 Uhr“, „19 Uhr“, „19:30“, auch mit „Beginn:“, „ab“ oder „um“ davor. Sie wandert aus dem Titel in die Uhrzeit des Termins. „19.30“ ohne „Uhr“ bleibt im Titel, weil es auch ein Datum sein könnte.
- **Von–bis** („19–22 Uhr“): Es zählt der Beginn, das Ende steht in der Notiz.
- Ohne Uhrzeit ist der Termin ganztägig.

### Aufräumen

- Ist der Titel leer und steht Text in der Ortsspalte, wird er zum Titel (etwa „Ferien – kein Schach“).
- Steht in der Ortsspalte kein Ort, sondern wer spielt („1.–3. Mannschaft“, „1.(H) + 2.(A)“), kommt das in die Notiz.
- Eine **Zeile ohne Datum** direkt unter einem Termin ist entweder der Rest eines umbrochenen Textes oder ein weiterer Termin am selben Tag. Als Rest gilt sie, wenn der Titel darüber offen endet („mit“, „und“, Komma), sie klein beginnt oder die Zelle darüber voll war. Hat sie eine eigene Uhrzeit, ist sie ein eigener Termin. Die Vorschau zeigt, wie die App es gelesen hat.
- Andere Zeilen ohne Datum (Überschriften, Fußzeilen) lässt die App weg.

### Abgleich mit dem Kalender

Die App vergleicht jeden Termin nur mit den Einträgen **am selben Tag** – eigene Termine, auch aus wöchentlichen Reihen, und Spiele aus dem Spielplan.

| Abgleich | Bedeutung | Angehakt |
|---|---|---|
| neu | am selben Tag steht nichts Ähnliches | ja |
| ähnlich vorhanden | mindestens die Hälfte der Wörter des kürzeren Titels kommt im anderen vor, oder die Titel haben mindestens die Hälfte ihrer Buchstabenpaare gemeinsam (fängt Tippfehler) | – |
| schon vorhanden | gleicher Titel, Schreibweise und Uhrzeit im Titel zählen nicht | – |

- Kurze Wörter („der“, „und“, „mit“) und Zahlen zählen beim Vergleich nicht. „Blitz“ passt zu „Blitzturnier“.
- **Mannschaftskämpfe:** Steht an dem Tag ein Spiel im Spielplan, gilt ein Termin mit „Mannschaft“, „Punktspiel“ oder „Spieltag“ im Text als schon vorhanden.
- Steht dieselbe Zeile zweimal in der PDF, gilt die zweite als schon vorhanden.
- Bei „neu“ nennt die Vorschau, was sonst an dem Tag ansteht („Am selben Tag: Vereinsabend“).
- Ein verschobener Termin gilt als neu; der alte bleibt im Kalender stehen.

Beispiel: Beim SC Musterstadt steht der Vereinsabend als wöchentlicher Termin im Kalender. Aus dem Halbjahresplan ist „Vereinsabend“ schon vorhanden, „Vereinsabend/Vorstandssitzung“ ähnlich vorhanden und „Monatsblitz“ neu.

### Was übernommen wird

- Jeder angehakte Termin wird ein einmaliger Termin mit Titel, Datum, Uhrzeit, Ort und Notiz. Hakst du einen vorhandenen an, entsteht er zusätzlich.
- Vor dem Import legt die App den Stand von vorher im Datenordner unter „backups“ ab (Datei „termine-…-import.json“).

### Was nicht geht

- eingescannte PDFs ohne Text
- Kalender als Monatsraster (ein Kästchen je Tag)
- englische Monatsnamen

⬅️ Zurück zu [Import](Import)
