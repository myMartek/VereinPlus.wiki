# Android

Die App für Android hat dieselben Seiten wie die App für iPhone und iPad, angepasst an Android: Navigation unten, Seiten und Dialoge im Stil von Android. Sie braucht **Android 8 oder neuer**.

## Installieren

| Weg | |
|---|---|
| **Google Play** (Test) | Der Link zum Test folgt in Kürze. |
| **APK-Datei** | `VereinPlus-…-android.apk` unter [Releases](https://github.com/myMartek/VereinPlus/releases/latest) – der Zwischenstand bis Google Play |

**APK installieren:**

1. Die Datei `VereinPlus-…-android.apk` auf dem Handy herunterladen.
2. Antippen. Beim ersten Mal fragt Android, ob der Browser (oder die Dateien-App) Apps installieren darf: **Einstellungen** öffnen, **Aus dieser Quelle zulassen** einschalten, zurück und **Installieren** tippen.
3. Google Play Protect kann warnen, weil die App nicht aus dem Play Store kommt: **Trotzdem installieren** wählen.

Auf dem Startbildschirm heißt die App **Verein+**.

Die APK aktualisiert sich nicht selbst: Für eine neue Version die neue APK genauso installieren, Daten und Einstellungen bleiben dabei erhalten. Sobald die App bei Google Play ist, kommen Updates von dort. **Wechsel von der APK zu Google Play:** Die APK-Version erst deinstallieren, dann aus Google Play installieren – Android lässt die beiden nicht übereinander installieren. Mit [Synchronisierung](Synchronisierung) holt sich die App danach alles vom Sync-Dienst; ohne sie gehen die Daten der APK-Version verloren: Ein geteiltes Backup (**Mehr › Einstellungen › Automatisches Backup › Neuestes Backup teilen …**) liest Android nicht wieder ein, es taugt nur als Sicherung, etwa für den Desktop.

## Aufbau

Unten stehen die Reiter **Übersicht**, **Nächstes Spiel**, **Für mich**, **Mitglieder** und **Mehr**. Fehlt einer Person das Recht für eine dieser Seiten, rückt **Spielpläne** nach. Unter **Mehr** liegen alle übrigen Seiten, etwa Spielpläne, DWZ, Mannschaftskämpfe, Statistiken, FIDE-Partien, Kalender, Ehrungen, Listen, Import, Einstellungen und diese Anleitung. Die Lupe oben in **Mehr** sucht über alles. Die **Zurück**-Geste schließt Detailseiten und Dialoge.

## Mit dem Verein verbinden

Wie am iPhone: **Mehr → Einstellungen → Synchronisierung** öffnen, dort steht der Code für den Admin; der Rest steht unter [Synchronisierung](Synchronisierung).

## Brett und Züge

Im Gegnerprofil und beim Durchspielen einer Partie zieht man durch **Antippen** (Figur, dann Zielfeld) oder durch **Ziehen** mit dem Finger. Den wahrscheinlichsten Zug zeigt die App als grauen Geisterzug; ein Tipp darauf spielt ihn. **Stockfish** analysiert die Stellung wie auf den anderen Geräten, siehe [Stellung analysieren](Stellung-analysieren).

## Spielstätte und Karte

Bei **Nächstes Spiel** zeigt eine kleine Karte (OpenStreetMap) die Spielstätte. Antippen öffnet sie in der Karten-App; **Google Maps** startet direkt die Route.

## Push-Nachrichten

Unter **Mehr › Einstellungen › Benachrichtigungen** lassen sich Nachrichten zum Spieltag einschalten. Beim ersten Einschalten fragt Android, ob die App Mitteilungen schicken darf. Siehe [Benachrichtigungen](Benachrichtigungen).

## Kalender

Unter **Mehr › Kalender › Teilen-Symbol › Mit Handy-Kalender abgleichen** trägt die App Spieltage, Termine, Geburtstage und Jubiläen in einen eigenen Kalender auf dem Handy ein und hält ihn aktuell; den **Namen des Kalenders** wählst du selbst. Android fragt dafür einmal nach dem Zugriff auf den Kalender. Der Kalender liegt unter einem eigenen Konto **Verein+** nur auf dem Handy. **In Google Kalender einmal einschalten:** oben rechts auf das eigene Profilbild tippen und **Verein+** aktivieren.

Im selben Menü liegen **Kalenderdatei teilen …** und, mit Synchronisierung, **Kalender abonnieren …**, siehe [Kalender abonnieren](Kalender#kalender-abonnieren).

## Drucken und PDF

Listen, Urkunden und Auswertungen gehen über den Druckdialog von Android an einen Drucker oder mit **Als PDF speichern** in eine Datei. **Als PDF teilen …** gibt die Datei direkt an Mail, Messenger oder Drive weiter. Unter Listen & Druck gibt es zusätzlich **Als Excel teilen …** und **Als CSV teilen …**. Im Planer stehen **Aufstellung kopieren** und **Aufstellung teilen …**, im Spielbericht **Im Ergebnisdienst öffnen**.

➡️ [Synchronisierung](Synchronisierung)
