# Datenschutz

Eine Mitgliederverwaltung enthält personenbezogene Daten. Diese Seite sagt, wo sie liegen und wohin die App Verbindungen aufbaut.

## Wo die Daten liegen

- **Ohne Synchronisierung** liegen alle Daten nur auf dem eigenen Rechner, als JSON-Dateien im [Speicherort](Einstellungen#daten), dazu die automatischen Backups.
- **Mit Synchronisierung** liegen sie zusätzlich auf dem [Sync-Dienst](Sync-Dienst-betreiben) und auf jedem verbundenen Gerät, jeweils nur so weit, wie die Rechte des Nutzers reichen.
- **Wer den Sync-Dienst betreibt, kann die Daten lesen.** Er sollte daher dem Verein oder einem Vereinsmitglied gehören.
- **Private Einträge** (etwa an welchem Brett ich spiele) gehen nur an die eigenen Geräte, nicht an andere Nutzer und nicht an Admins.

## Welche Dienste die App abfragt

Die App holt öffentliche Daten. **Mitgliederdaten schickt sie an keinen dieser Dienste.**

| Dienst | Wofür |
|---|---|
| Deutscher Schachbund (`schachbund.de`) | DWZ-Liste und Vereinssuche |
| Ergebnisdienst des Landesverbands (`*.liga.nu`) | Spielpläne, Tabellen, Spielberichte |
| OpenStreetMap | Adressen der Spielstätten und Kartenbilder |
| GitHub | Updates; Stockfish, nur nach Rückfrage |
| Sync-Dienst | Synchronisierung und FIDE-Partien, nur wenn eingerichtet |

## Benachrichtigungen

- Wer Benachrichtigungen einschaltet, hinterlegt beim Sync-Dienst seine Schalter und bei iPhone und iPad eine **Push-Kennung**: die Adresse des Geräts bei Apples Push-Dienst. Sie verrät keinen Namen, gehört aber zu einem Gerät. Wird das Gerät abgemeldet, ist sie weg.
- Die Nachrichten laufen über **Apple**. Sie enthalten nur öffentliche Verbandsdaten: Mannschaften, Ergebnisse, Tabellenplatz. Keine Spielernamen, keine Mitgliederdaten.
- Der Sync-Dienst ruft dafür selbst beim Ergebnisdienst des Verbands ab, wie sonst die App.

## Partien

Die [FIDE-Partien](FIDE-Partien) stammen aus öffentlichen Sammlungen: der LumbrasGigabase (CC BY-NC 4.0) und den Übertragungen auf Lichess (CC BY-SA 4.0). Es sind Turnierpartien, die bereits veröffentlicht sind.

## Dieses Projekt

Das Repository auf GitHub enthält **keine Mitgliederdaten**. Tests, Beispieldaten und alle Bilder dieser Anleitung verwenden erfundene Namen und Vereine.

➡️ [Hilfe und FAQ](Hilfe-und-FAQ)
