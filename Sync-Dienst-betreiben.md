<!-- app: sync.verwalten -->
# Sync-Dienst betreiben

Diese Seite ist für Technikinteressierte. Wer die App nur nutzt, braucht sie nicht.

Der Sync-Dienst ist ein kleines Node.js-Programm. Er hält die Vereinsdaten für alle angemeldeten Geräte, prüft jede Änderung gegen die Rechte und meldet sie sofort an die anderen Geräte. Dazu kommt der **Partiendienst** für [FIDE-Partien](FIDE-Partien).

Die vollständige Anleitung steht im Repository: **[server/README.md](https://github.com/myMartek/VereinPlus/blob/main/server/README.md)**.

## Kurz

- **Voraussetzung:** ein kleiner Linux-Server mit Node.js 20 oder neuer und einem HTTPS-Proxy davor (etwa Caddy). Für den Partiendienst zusätzlich 7-Zip und zstd und einige GB Platz.
- **Bauen:** `npm run build:server` erzeugt eine einzelne Datei `server/dist/sync-server.mjs` ohne Fremdpakete.
- **Als Container:** `server/Dockerfile` baut ein Bild mit Node 22, 7-Zip und zstd.

```bash
npm run build:server && docker build -f server/Dockerfile -t mitglieder-sync server/dist
```

## Einstellungen

| Variable | Vorgabe | Bedeutung |
|---|---|---|
| `PORT` | `8787` | Port des Dienstes |
| `HOST` | `127.0.0.1` | Nur lokal lauschen; nach außen geht es über den HTTPS-Proxy |
| `DATA_DIR` | `./sync-data` | Ordner für die Vereinsdaten |
| `ALLOW_NEW_CLUBS` | `1` | `0` verbietet weitere Vereine |
| `GAMES_PCLOUD_LINK` | leer | Öffentlicher pCloud-Ordner mit der Datei der LumbrasGigabase; leer: ohne sie |
| `GAMES_LICHESS` | `1` | `0` schaltet die Übertragungen auf Lichess als Partienquelle aus |
| `SCHEDULE_AUTO` | `1` | `0` schaltet den Spielplan-Dienst ab (Abruf beim Verband und Benachrichtigungen) |
| `APNS_KEY_FILE`, `APNS_KEY_ID`, `APNS_TEAM_ID`, `APNS_TOPIC` | leer | Schlüssel aus dem Apple-Entwicklerkonto für Push an iPhone und iPad; ohne bekommen iPhone und iPad keine Mitteilungen |
| `FCM_SERVICE_ACCOUNT_FILE` | leer | Dienstkonto-Schlüssel (JSON) des Firebase-Projekts für Push an Android; ohne bekommen Android-Handys keine Mitteilungen |
| `NODE_EXTRA_CA_CERTS` | leer | Für Vereine aus Brandenburg: Pfad zum Zwischenzertifikat „RapidSSL TLS RSA CA G1“ von DigiCert (`https://cacerts.digicert.com/RapidSSLTLSRSACAG1.crt.pem`). schachligen.de liefert es nicht mit, ohne schlägt dort der Abruf fehl |

## Die App auf den eigenen Dienst zeigen

Die Adresse des Dienstes ist in der App fest hinterlegt (`SYNC_SERVER` in `src/shared/sync.ts`). Für einen eigenen Dienst die Adresse dort ändern und die App selbst bauen, siehe [README](https://github.com/myMartek/VereinPlus#entwicklung).

## Sicherheit

- **Wer den Server betreibt, kann die Mitgliederdaten lesen.** Er sollte daher dem Verein oder einem Mitglied gehören; bei einem Hoster braucht es dessen Vertrag zur Auftragsverarbeitung.
- Den Ordner `DATA_DIR` regelmäßig sichern. Jedes Gerät hat zusätzlich eine vollständige eigene Kopie.

➡️ [Datenschutz](Datenschutz)
