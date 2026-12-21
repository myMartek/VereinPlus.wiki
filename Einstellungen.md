# Einstellungen und Updates

Am Desktop haben die Einstellungen zwei Reiter: **Allgemein** und **[Synchronisierung](Synchronisierung)**. Auf iPhone, iPad und Android steht die Synchronisierung als Zeile oben in den Einstellungen.

![Einstellungen](images/einstellungen.jpg)

## Updates

- **Automatisch suchen:** Beim Start und alle sechs Stunden sieht die App auf GitHub nach einer neuen Version.
- **Jetzt suchen** sieht sofort nach.
- **Änderungen anzeigen** listet, was jede Version gebracht hat.
- **Version … installieren** lädt das Update und startet die App neu. Lässt es sich nicht von selbst installieren, führt **Zur Download-Seite** zum Download.

Meist lädt ein Update **nur den App-Code** (unter 1 MB). Das ganze Programm (gut 100 MB) kommt nur, wenn sich Electron ändert, die Grundlage der Desktop-App. Startet eine neue Version nicht sauber, fällt die App von selbst auf die vorige zurück.

Auf iPhone und iPad kommen Updates über TestFlight, siehe [iPhone und iPad](iPhone-und-iPad); unter Android über Google Play oder eine neue APK, siehe [Android](Android).

## Dieses Gerät

**Ich bin:** Welches Mitglied du bist. Davon hängt [Nächstes Spiel](Naechstes-Spiel) ab: deine Spiele, dein Brett, deine Farbe. Die Wahl gilt nur auf diesem Gerät. Ist dein Nutzer in der Synchronisierung mit einem Mitglied verknüpft, ist es dieses Mitglied; ändern kann das ein Admin. Sonst wählst du dich selbst aus.

## Daten

- **Speicherort:** der Ordner, in dem alle Daten als JSON-Dateien liegen. **Speicherort ändern…** verschiebt sie; liegt im neuen Ordner schon ein Bestand, fragt die App, ob sie ihn verwenden oder überschreiben soll.
- **Ordner öffnen** zeigt ihn im Finder bzw. Explorer.

## Benachrichtigungen

Nur mit Synchronisierung: je Mannschaft „Spieltag komplett“ und „Unser Ergebnis“, gilt für dieses Gerät. Siehe [Benachrichtigungen](Benachrichtigungen).

## Automatisches Backup

Die App sichert alle Vereinsdaten und das Logo als ZIP-Datei. Die Prüfung läuft beim Start und stündlich.

- **Häufigkeit** und **Aufbewahrung:** entweder als **Staffel** (das neueste je Tag, dann je Woche, dann je Monat) oder einfach die **letzten Backups**.
- **Ordner:** Ein Ordner in iCloud Drive oder OneDrive bewahrt die Backups auch außerhalb des Rechners auf.
- **Jetzt sichern** legt sofort ein Backup an.
- **Wiederherstellen:** Im Kalender sind Tage mit Backup markiert. Vor dem Zurückspielen zeigt die App, was sich gegenüber heute ändert (Mitglieder, Spieltage, Ergebnisse, Termine). Den Stand davor sichert sie 30 Tage lang. Mit Synchronisierung darf nur zurückspielen, wer das Recht „Nutzer und Berechtigungsgruppen verwalten“ hat; dann übernehmen alle Geräte des Vereins diesen Stand.

Auf iPhone und iPad liegen die Backups im Ordner der App, sichtbar in der Dateien-App unter „Auf meinem iPhone“; unter Android im Speicher der App. Einen anderen Ordner wählt man dort nicht. **Neuestes Backup teilen …** kopiert das letzte Backup in einen anderen Ordner oder Cloud-Speicher. Zurückspielen lassen sich nur Backups aus dem Speicher der App; ein geteiltes ZIP liest Android nicht wieder ein.

<!-- app: einstellungen.bearbeiten -->
## Verein

- **Verein suchen** füllt Name, Vereinsnummer (ZPS) und Landesverband aus der Vereinsliste des Schachbunds; die Felder lassen sich auch von Hand ausfüllen.
- **Landesverband (LV)**, die erste Stelle der Vereinsnummer: bestimmt, welche DWZ-Liste die App lädt und wo sie Spielpläne und Ergebnisse abruft (siehe [Ligadaten](Ligadaten)).
- **Gründungsdatum** erscheint in der [Übersicht](Uebersicht).
- **Mitgliederzahlen vollständig ab Jahr:** ab wann Ein- und Austritte vollständig erfasst sind; die Diagramme der Übersicht beginnen frühestens mit diesem Jahr, siehe [Übersicht: Details](Uebersicht-Details).
- **Logo** erscheint auf Listen und Urkunden.

Mit Synchronisierung steht hier auch **Spielpläne automatisch abrufen**: Der Sync-Dienst holt Spielpläne und Ergebnisse selbst, um 5 und 23 Uhr und am Spieltag alle 5 Minuten. Geänderte Ergebnisse übernimmt er erst, wenn jemand sie bestätigt, siehe [Benachrichtigungen](Benachrichtigungen#abweichende-ergebnisse-bestätigen).

<!-- app: einstellungen.bearbeiten -->
## Funktionen im Verein

Die Liste der Funktionen (Vorsitzender, Kassenwart, Jugendwart …), die man Mitgliedern geben kann. Über **Neue Funktion** und **Hinzufügen** kommt eine dazu, **Entfernen** nimmt eine aus der Liste; Mitglieder mit dieser Funktion behalten sie. **… aus den Mitgliedern übernehmen** holt Funktionen, die bei Mitgliedern eingetragen sind, aber hier noch fehlen.

Je Funktion legst du fest, ob sie **im Vorstandsverteiler** steht, also im Verteiler „Vorstand und Funktionsträger“ unter [Mitglieder](Mitglieder).

Mit Synchronisierung hängt an jeder Funktion eine **Berechtigungsgruppe**. Die **Standardgruppe** bekommen verknüpfte Mitglieder ohne Funktion mit eigener Gruppe. Siehe [Synchronisierung](Synchronisierung#rechte-berechtigungsgruppen).

<!-- app: dwz.abrufen -->
## DWZ-Aktualisierung

Wann die App die DWZ-Liste des Schachbunds holt: nur manuell, bei jedem Start, täglich, wöchentlich oder monatlich. Überfälliges holt sie beim Start nach.

<!-- app: einstellungen.bearbeiten -->
## Leistungszahl

Ab wie vielen Partien mit bekannter Gegner-DWZ eine Leistung erscheint und unter wie vielen sie grau steht, als Zeichen für eine unsichere Zahl.

## Nur auf iPhone, iPad und Android

- **Urkunden-Vorgaben:** Ort und Unterzeichner für alle Urkunden; dieselben Felder stehen auch im Urkunden-Editor der [Ehrungen](Ehrungen) unter „Für alle Urkunden“, wie am Desktop.
- **Ignorierte Vorschläge:** Vorschläge aus der DWZ-Liste, die du auf der Seite [DWZ](DWZ) ignoriert hast; hier lassen sie sich zurückholen.

## Über

Version, Lizenz (MIT) und der Link zum Quelltext auf GitHub. Auf iPhone, iPad und Android stehen hier auch **Änderungen** (was jede Version gebracht hat) und **Bestand** (wie viele Mitglieder und Einzelergebnisse auf dem Gerät liegen); den Abschnitt „Updates“ gibt es dort nicht.

➡️ [Sync-Dienst betreiben](Sync-Dienst-betreiben)
