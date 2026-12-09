# Hilfe und FAQ

## Installation

**macOS sagt, die App könne nicht geöffnet werden.**
Die App ist nicht mit einem bezahlten Apple-Zertifikat signiert. Meldung schließen, dann unter *Systemeinstellungen → Datenschutz & Sicherheit* auf **Dennoch öffnen** klicken. Das ist nur einmal nötig.

**Windows zeigt einen blauen SmartScreen-Hinweis.**
**Weitere Informationen** und dann **Trotzdem ausführen** wählen.

**Welche Mac-Datei brauche ich?**
Apple-Chip (M1 und neuer): `VereinPlus-…-mac-arm64.dmg`. Intel: `VereinPlus-…-mac-x64.dmg`. Im Zweifel: Apple-Menü → *Über diesen Mac*.

## Updates

**Ich habe noch „Schachverein Mitgliederverwaltung“. Muss ich neu installieren?**
Nein. Seit Version 2.8 heißt die App Verein+. Das Update kommt wie jedes andere über die App; Daten, Einstellungen und Speicherort bleiben. Am Mac benennt sich die App beim ersten Start selbst in **Verein+** um, unter Windows heißen Startmenü-Eintrag und Verknüpfung danach Verein+.

**Warum ist ein Update manchmal winzig und manchmal groß?**
Meist ändert sich nur der App-Code; dann lädt die App unter 1 MB. Das ganze Programm kommt nur, wenn sich Electron ändert, die Grundlage der Desktop-App.

**Nach einem Update startet die App nicht richtig.**
Startet eine neue Code-Version nicht sauber, nimmt die App beim nächsten Start von selbst wieder den vorigen Stand. Hilft das nicht: die neueste Version von der [Download-Seite](https://github.com/myMartek/VereinPlus/releases/latest) installieren. Die Daten bleiben dabei erhalten.

## Daten

**Geht die App ohne Internet?**
Ja. Mitglieder, Listen, Statistiken, Spielpläne und auch die FIDE-Partien liegen auf dem Gerät. Nur zum Abrufen neuer DWZ, Spielpläne, Karten und Updates braucht sie Netz. Mit Synchronisierung gehen Änderungen raus, sobald wieder Netz da ist.

**Wie ziehe ich auf einen neuen Rechner um?**
Ohne Synchronisierung: den [Speicherort](Einstellungen#daten) auf den neuen Rechner kopieren und dort mit **Speicherort ändern… → Vorhandene verwenden** wählen. Mit Synchronisierung: auf dem neuen Rechner **Einstellungen → Synchronisierung** öffnen und den Code von einem Admin bestätigen lassen (oder selbst, als weiteres eigenes Gerät).

**Ich habe etwas versehentlich gelöscht.**
Unter **Einstellungen → Automatisches Backup** einen früheren Stand wählen. Die App zeigt vorher, was sich ändert, und sichert den jetzigen Stand. Mit Synchronisierung braucht das Zurückspielen das Recht „Nutzer und Berechtigungsgruppen verwalten“, und alle Geräte übernehmen den Stand.

## Spielbetrieb

**Spielpläne zeigt „kein Ergebnisdienst“.**
Welche Verbände und Bezirke die App lesen kann, zeigt [Ligadaten](Ligadaten). Fehlen trotzdem Ligen, unter [Einstellungen](Einstellungen#verein) Vereinsnummer, Landesverband und Vereinsnamen prüfen, am besten über **Verein suchen**.

**Bei FIDE-Partien steht nichts.**
Die Partien kommen über den Sync-Dienst. Ohne Synchronisierung gibt es sie nicht. Mit Synchronisierung erst einmal unter [Spielpläne](Spielplaene) aktualisieren; daraus weiß der Dienst, welche Spieler zu euren Ligen gehören.

**Warum hat ein Spieler keine Partien?**
Gesammelt werden Partien, die in der LumbrasGigabase oder in den Übertragungen auf Lichess stehen, meist also aus Turnieren mit Elo-Auswertung. Wer nur in der Liga spielt, hat oft keine.

## Noch Fragen?

Fehler und Wünsche gern als [Issue auf GitHub](https://github.com/myMartek/VereinPlus/issues).

➡️ [Start](Home)
