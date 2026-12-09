# DWZ: Details

Diese Seite ergänzt [DWZ](DWZ) für alle, die genauer wissen wollen, wie die App rechnet.

## Woher die Liste kommt

Der Deutsche Schachbund bietet je Landesverband eine Datei mit allen Spielern zum Herunterladen an. Die App lädt die Datei deines Landesverbands und behält daraus nur die Spieler mit deiner Vereinsnummer.

- Den Landesverband nimmt die App aus den Einstellungen. Fehlt er dort, gilt das erste Zeichen der Vereinsnummer.
- Ohne Vereinsnummer ruft die App nichts ab und bittet dich, sie in den Einstellungen einzutragen.
- Das Datum „Stand“ oben auf der Seite stammt aus der Datei des Schachbunds, „abgerufen am“ ist der Tag des Downloads.
- Den Verein suchst du in den Einstellungen per Nummer oder Name. Die bundesweite Vereinsliste dafür merkt sich die App eine Woche lang.

## So findet die App das passende Mitglied

Für jeden Spieler der Verbandsliste prüft die App der Reihe nach:

| Schritt | Vergleich |
|---|---|
| 1 | Gleiche Spieler-ID des Schachbunds, die schon beim Mitglied gespeichert ist |
| 2 | Gleiche Mitgliedsnummer und gleicher Nachname |
| 3 | Gleicher Nachname und gleicher Vorname |

Bei Mitgliedsnummern zählen führende Nullen nicht: „0042“ und „42“ sind gleich.

Namen vergleicht die App großzügig. Groß- und Kleinschreibung, Leerzeichen, Bindestriche und Akzente spielen keine Rolle. Umlaute gelten als aufgelöst, „Müller“ passt also zu „Mueller“.

Gibt es mehrere Mitglieder mit demselben Namen, nimmt die App zuerst das mit dem passenden Geburtsjahr. Sonst das erste, das nicht abgemeldet ist.

Jedes Mitglied bekommt pro Abgleich höchstens einen Spieler.

## Was übernommen wird

| Feld | Verhalten |
|---|---|
| DWZ, Index, letzte Auswertung | wird immer auf den Wert der Liste gesetzt |
| Elo, FIDE-Titel | wird immer auf den Wert der Liste gesetzt, also auch geleert |
| Spieler-ID des Schachbunds | wird gesetzt, wenn die Liste eine hat |
| FIDE-ID | nur, wenn beim Mitglied noch keine steht |
| Mitgliedsnummer | nur, wenn beim Mitglied noch keine steht |

Andere Felder wie Adresse, Status oder Geburtsdatum fasst der Abgleich nicht an.

Ein Mitglied zählt nur dann als „aktualisiert“, wenn sich wirklich etwas geändert hat. Nur dann legt die App vorher eine Sicherung an.

## Der DWZ-Verlauf

Bei jedem Abgleich vergleicht die App mit dem letzten Eintrag im Verlauf. Ein neuer Eintrag entsteht, wenn sich die DWZ oder der Monat der letzten Auswertung geändert hat. Spieler ohne DWZ bekommen keinen Eintrag.

Gespeichert werden Auswertung, DWZ, Index und der Tag des Abrufs. Im Mitglied erscheint der Verlauf ab zwei Einträgen, etwa „03/2026: 1612“.

## Vorschläge und Abweichungen

Die App vergleicht beide Richtungen:

- **Neue Mitglieder vorschlagen:** Spieler der Liste, die zu keinem Mitglied passen.
- **Nicht in der Verbandsliste:** aktive und passive Mitglieder, die zu keinem Spieler passen.

„Hinzufügen…“ öffnet ein neues Mitglied mit Name, Mitgliedsnummer, Geschlecht, FIDE-ID, Nation und den Wertungszahlen. Steht der Spieler in der Liste als passiv, ist der Status „Passiv“, sonst „Aktiv“. Das Geburtsjahr steht als Hinweis dabei, das genaue Datum trägst du selbst ein.

„Ignorieren“ blendet einen Vorschlag aus. Unter „Ignorierte Vorschläge“ holst du ihn mit „Wieder vorschlagen“ zurück.

Hast du die Vereinsnummer geändert, zeigt die App keine Vorschläge aus der Liste des alten Vereins.

## Die Rangliste

Die Tabelle zeigt alle Spieler der Liste, sortiert nach DWZ, bei Gleichstand nach Nachname. Spieler ohne DWZ stehen am Ende ohne Platz. Die Spalte „In der App“ zeigt den Status des Mitglieds oder „fehlt“.

## Der Zeitplan

| Einstellung | Die App ruft ab, wenn der letzte Abruf älter ist als … |
|---|---|
| Nur manuell | nie von selbst |
| Bei jedem Programmstart | eine Stunde, und nur beim Start |
| Täglich | 24 Stunden |
| Wöchentlich (Voreinstellung) | 7 Tage |
| Monatlich | 30 Tage |

Die App prüft das kurz nach dem Start; am Desktop danach stündlich, solange sie offen ist. Der Zeitplan gilt nur für dieses Gerät.

Im gemeinsamen Verein ruft nur ab, wer das Recht „DWZ beim Schachbund abrufen“ hat. Alle anderen bekommen die neuen Zahlen über die Synchronisierung.

⬅️ Zurück zu [DWZ](DWZ)
