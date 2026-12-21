# Erste Schritte

## Was du brauchst

| | |
|---|---|
| **Mac** | macOS mit Apple-Chip oder Intel |
| **Windows** | Windows 10 oder neuer, 64 Bit |
| **iPhone oder iPad** | Über TestFlight, siehe [iPhone und iPad](iPhone-und-iPad) |
| **Android-Handy** | Android 8 oder neuer, siehe [Android](Android) |
| **Internet** | Für DWZ-Abgleich, Spielpläne, Karten und Updates. Alles andere geht auch offline. |

## Installieren

1. **Laden:** Auf der [Download-Seite](https://github.com/myMartek/VereinPlus/releases/latest) die passende Datei wählen:
   - Mac mit Apple-Chip (M1 und neuer): `VereinPlus-…-mac-arm64.dmg`
   - Mac mit Intel-Prozessor: `VereinPlus-…-mac-x64.dmg`
   - Windows: `VereinPlus-…-windows-x64.msi`
2. **Mac:** Die dmg-Datei öffnen und die App in den Ordner **Programme** ziehen. Beim ersten Start warnt macOS, weil die App nicht mit einem bezahlten Apple-Zertifikat signiert ist. Meldung schließen, dann unter *Systemeinstellungen → Datenschutz & Sicherheit* auf **Dennoch öffnen** klicken.
3. **Windows:** Die msi-Datei starten. Im blauen SmartScreen-Hinweis **Weitere Informationen** und dann **Trotzdem ausführen** wählen.

Updates kommen danach von selbst, siehe [Einstellungen und Updates](Einstellungen#updates).

## Einrichten

1. **Verein:** Unter **Einstellungen** den eigenen Verein suchen (Name oder Vereinsnummer) und übernehmen. Damit kennt die App Vereinsnummer (ZPS) und Landesverband.
2. **Mitglieder:** Unter **[Import](Import)** die bisherige Mitgliederliste aus Excel oder CSV übernehmen – oder Mitglieder von Hand anlegen.
3. **DWZ:** Unter **[DWZ](DWZ)** die aktuelle Liste des Schachbunds laden.
4. **Spielpläne:** Unter **[Spielpläne](Spielplaene)** auf **Aktualisieren** klicken. Die App holt Tabellen und Spielpläne aller eigenen Mannschaften.

Arbeiten mehrere Personen oder Geräte mit den Vereinsdaten, geht es weiter unter **[Synchronisierung](Synchronisierung)**.

## Der Aufbau der App

Links steht die Navigation, rechts der Inhalt. Die Seiten sind in Gruppen geordnet: oben die **Übersicht**, darunter **Ich** (Nächstes Spiel, Für mich), **Verein** (Mitglieder, DWZ, Ehrungen, Kalender), **Spielbetrieb** (Spielpläne, Mannschaftskämpfe, Statistiken, FIDE-Partien) und **Verwaltung** (Listen & Druck, Import), ganz unten Einstellungen und Anleitung. Gibt dein Zugang in einer Gruppe keine Seite frei, fehlt die ganze Gruppe samt Überschrift. Am iPhone und unter Android steht dieselbe Ordnung unter **Mehr**.

Mit **Cmd+K** (Mac) bzw. **Strg+K** (Windows) durchsuchst du alles: Mitglieder, Spieler, eigene Spiele aus dem Spielplan und Seiten.

![Die Mitgliederliste](images/mitglieder.jpg)

## Die Anleitung in der App

Diese Anleitung steht auch in der App: am Desktop unter **Anleitung** in der Seitenleiste, am iPhone und unter Android unter **Mehr › Anleitung**. Das **?** oben rechts auf jeder Seite springt direkt zur passenden Stelle; auf dem iPhone steht es bei manchen Seiten als „Anleitung zu dieser Seite“ im Menü „…“, unter Android geht es über **Mehr › Anleitung**. Einmal geöffnete Seiten gibt es auch ohne Netz. Mit Synchronisierung zeigt die App nur die Seiten und Abschnitte, die zu deinem Zugang passen – wer zum Beispiel keine Nutzer verwaltet, sieht dort nichts zur Rechteverwaltung. Hier im Wiki steht immer alles.

## Ausprobieren ohne echte Daten

Wer die Desktop-App erst kennenlernen will, kann einen erfundenen Beispielverein anlegen. Das Skript liegt im Quellcode und braucht Node.js:

```bash
node scripts/demo-data.mjs ~/Desktop/demo-verein
```

Den Ordner dann in den Einstellungen als Speicherort wählen („Vorhandene verwenden“).

## Weiter

➡️ [Übersicht](Uebersicht)
