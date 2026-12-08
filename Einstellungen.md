# Einstellungen und Updates

Die Einstellungen haben zwei Reiter: **Allgemein** und **[Synchronisierung](Synchronisierung)**.

![Einstellungen](images/einstellungen.jpg)

## Updates

- **Automatisch suchen:** Beim Start und alle sechs Stunden sieht die App auf GitHub nach einer neuen Version.
- **Änderungen anzeigen** listet, was jede Version gebracht hat.
- **Version … installieren** lädt das Update und startet die App neu.

Meist lädt ein Update **nur den App-Code** (unter 1 MB). Das ganze Programm (gut 100 MB) kommt nur, wenn sich Electron ändert, die Grundlage der Desktop-App. Startet eine neue Version nicht sauber, fällt die App von selbst auf die vorige zurück.

Auf iPhone und iPad kommen Updates über TestFlight, siehe [iPhone und iPad](iPhone-und-iPad); unter Android über Google Play oder eine neue APK, siehe [Android](Android).

## Dieses Gerät

**Ich bin:** Welches Mitglied du bist. Davon hängt [Nächstes Spiel](Naechstes-Spiel) ab: deine Spiele, dein Brett, deine Farbe. Die Wahl gilt nur auf diesem Gerät. Mit Synchronisierung ist es das Mitglied, mit dem dein Nutzer verknüpft ist; ändern kann das ein Admin.

## Daten

- **Speicherort:** der Ordner, in dem alle Daten als JSON-Dateien liegen. **Speicherort ändern…** verschiebt sie; liegt im neuen Ordner schon ein Bestand, fragt die App, ob sie ihn verwenden oder überschreiben soll.
- **Ordner öffnen** zeigt ihn im Finder bzw. Explorer.

## Benachrichtigungen

Nur mit Synchronisierung: je Mannschaft „Spieltag komplett“ und „Unser Ergebnis“, gilt für dieses Gerät. Siehe [Benachrichtigungen](Benachrichtigungen).

## Automatisches Backup

Die App sichert alle Vereinsdaten und das Logo als ZIP-Datei. Die Prüfung läuft beim Start und stündlich.

- **Häufigkeit** und **Aufbewahrung:** entweder als **Staffel** (das neueste je Tag, dann je Woche, dann je Monat) oder einfach die **letzten Backups**.
- **Ordner:** Ein Ordner in iCloud Drive oder OneDrive bewahrt die Backups auch außerhalb des Rechners auf.
- **Wiederherstellen:** Im Kalender sind Tage mit Backup markiert. Vor dem Zurückspielen zeigt die App, was sich gegenüber heute ändert (Mitglieder, Spieltage, Ergebnisse, Termine). Den Stand davor sichert sie 30 Tage lang.

## Verein

Name, Vereinsnummer (ZPS), Landesverband und Logo. Das Logo erscheint auf Listen und Urkunden.

Mit Synchronisierung steht hier auch **Spielpläne automatisch abrufen**: Der Sync-Dienst holt Spielpläne und Ergebnisse selbst (zweimal täglich, am Spieltag alle 5 Minuten).

## Funktionen im Verein

Die Liste der Funktionen (Vorsitzender, Kassenwart, Jugendwart …), die man Mitgliedern geben kann. Hier legst du fest, welche Funktionen zum **Vorstandsverteiler** gehören. Mit Synchronisierung hängt an jeder Funktion eine **Berechtigungsgruppe**, siehe [Synchronisierung](Synchronisierung#rechte-berechtigungsgruppen).

## DWZ-Aktualisierung

Wann die App die DWZ-Liste des Schachbunds holt: nur manuell, bei jedem Start, täglich, wöchentlich oder monatlich. Überfälliges holt sie beim Start nach.

## Leistungszahl

Ab wie vielen Partien mit bekannter Gegner-DWZ eine Leistung erscheint und unter wie vielen sie grau steht, als Zeichen für eine unsichere Zahl.

➡️ [Sync-Dienst betreiben](Sync-Dienst-betreiben)
