# Datenschutz

Eine Mitgliederverwaltung enthält personenbezogene Daten. Diese Seite sagt, wo sie liegen und wohin die App Verbindungen aufbaut.

## Wo die Daten liegen

- **Ohne Synchronisierung** liegen alle Daten nur auf dem eigenen Rechner, als JSON-Dateien im [Speicherort](Einstellungen#daten), dazu die automatischen Backups.
- **Mit Synchronisierung** liegen sie zusätzlich auf dem [Sync-Dienst](Sync-Dienst-betreiben) und auf jedem verbundenen Gerät, jeweils nur so weit, wie die Rechte des Nutzers reichen.
- **Wer den Sync-Dienst betreibt, kann die Daten lesen.** Er sollte daher dem Verein oder einem Vereinsmitglied gehören.
- **Private Einträge** (etwa an welchem Brett ich spiele) gehen nur an die eigenen Geräte, nicht an andere Nutzer und nicht an Admins.
- **Löschen:** Jeder Nutzer kann seinen Zugang beim Sync-Dienst selbst löschen, Admins den ganzen Verein; siehe [Zugang oder Verein löschen](Synchronisierung#zugang-oder-verein-löschen). Die Daten auf dem eigenen Gerät löscht man, indem man die App entfernt.

## Welche Dienste die App abfragt

Die App holt öffentliche Daten. **Mitgliederdaten schickt sie an keinen dieser Dienste.**

| Dienst | Wofür |
|---|---|
| Deutscher Schachbund (`schachbund.de`) | DWZ-Liste und Vereinssuche |
| Ergebnisdienste der Verbände (nuLiga `*.liga.nu`, DSB-Ergebnisdienst, Chess League Manager der Verbände, Ligensystem des Niedersächsischen Schachverbands, Ligamanager des Bayerischen Schachbunds, schachligen.de, ergebnisdienst.net; siehe [Ligadaten](Ligadaten)) | Spielpläne, Tabellen, Spielberichte, Mannschaftsmeldungen |
| OpenStreetMap | Adressen der Spielstätten und Kartenbilder |
| GitHub | Updates, die Anleitung in der App (aus dem Wiki); Stockfish, nur nach Rückfrage |
| Sync-Dienst | Synchronisierung und FIDE-Partien, nur wenn eingerichtet |

## Benachrichtigungen

- Wer Benachrichtigungen einschaltet, hinterlegt beim Sync-Dienst seine Schalter und bei iPhone, iPad und Android eine **Push-Kennung**: die Adresse des Geräts bei Apples Push-Dienst bzw. bei Google (Firebase Cloud Messaging). Sie verrät keinen Namen, gehört aber zu einem Gerät. Wird das Gerät abgemeldet, ist sie weg.
- Die Nachrichten laufen über **Apple** (iPhone, iPad) bzw. **Google** (Android). Sie enthalten nur öffentliche Verbandsdaten: Mannschaften, Ergebnisse, Tabellenplatz. Keine Spielernamen, keine Mitgliederdaten.
- Der Sync-Dienst ruft dafür selbst beim Ergebnisdienst des Verbands ab, wie sonst die App.

## Kalender-Abo

Wer den [Kalender abonniert](Kalender#kalender-abonnieren), bekommt einen Link mit einem langen, zufälligen Schlüssel. Der Sync-Dienst liefert darüber ohne Anmeldung genau die Einträge, die dieser Nutzer in der App sieht, also bei entsprechenden Rechten auch Geburtstage und Jubiläen. Den Link daher nicht weitergeben; **Neuen Link erstellen** macht den alten ungültig, **Abo beenden** löscht ihn.

## Partien

Die [FIDE-Partien](FIDE-Partien) stammen aus öffentlichen Sammlungen: der LumbrasGigabase (CC BY-NC 4.0) und den Übertragungen auf Lichess (CC BY-SA 4.0). Es sind Turnierpartien, die bereits veröffentlicht sind.

## Dieses Projekt

Das Repository auf GitHub enthält **keine Mitgliederdaten**. Tests, Beispieldaten und alle Bilder dieser Anleitung verwenden erfundene Namen und Vereine.

➡️ [Hilfe und FAQ](Hilfe-und-FAQ)
