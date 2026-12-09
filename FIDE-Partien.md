# FIDE-Partien und Gegnerprofil

Turnierpartien der Spieler aller Vereine, die in deinen Ligen spielen – zur Vorbereitung auf den Gegner. Das gibt es nur mit [Synchronisierung](Synchronisierung): Der Sync-Dienst des Vereins sucht die Partien heraus.

![Die Spielerliste](images/fide-partien.jpg)

## Woher die Partien kommen

- **LumbrasGigabase** (lumbrasgigabase.com, CC BY-NC 4.0): eine große Sammlung gewerteter Turnierpartien.
- **Übertragungen auf Lichess** (database.lichess.org, CC BY-SA 4.0): alle live übertragenen Brettpartien, monatlich neu – etwa Amateurmeisterschaften, Opens und Bundesliga.

Der Sync-Dienst behält nur Partien von Spielern mit FIDE-ID aus deinen Ligen. Die App lädt sie einmal komplett auf das Gerät; danach gehen Liste, Profile und Explorer auch ohne Internet.

## Die Spielerliste

- **Filter** nach Liga, Verein, Mannschaft und Name.
- **Sortieren** über die Spaltenköpfe (Name, Verein, DWZ, Elo, Partien), auf iPhone und Android über das Sortiermenü. Ein zweiter Klick dreht die Richtung.
- Es erscheinen nur Spieler, zu denen Partien bekannt sind.
- Oben steht der **Stand** der Partien auf dem Gerät. **Aktualisieren** holt neue Partien vom Sync-Dienst. Admins haben dazu **Jetzt prüfen** (mobil „Partiendienst jetzt prüfen“): Der Dienst liest dann seine Quellen neu ein, das dauert einige Minuten.

## Das Gegnerprofil

![Das Gegnerprofil](images/analyse.jpg)

- **Kopf:** Zahl der Partien und Zeitraum, davon Schnellschach und Blitz, Ergebnisse mit Weiß und mit Schwarz, Quote.
- **[Eröffnungen erkunden](Eroeffnungen-erkunden):** Brett aus deiner Sicht mit seinen Zügen in jeder Stellung.
- **Partienliste** daneben bzw. darunter: genau die Partien, die die gezeigte Stellung erreichten. Blitz- und Schnellschachpartien sind markiert.
- Ein Klick auf eine Partie öffnet sie zum **Durchspielen** – an der Stelle, an der sie die Stellung erreichte. Dort steht auch die Bedenkzeit.

## Bedenkzeit

Jede Partie ist als **klassisch**, **Schnellschach** oder **Blitz** eingeordnet:
- aus der Angabe der Bedenkzeit (bei Lichess-Übertragungen), sonst
- aus den Uhrzeiten in der Partie, sonst
- aus dem Turniernamen („Blitz“, „Schnellschach“, „Rapid“ …).

Fehlt alles, gilt die Partie als „vermutlich klassisch“. Blitzpartien sind oft experimenteller – darum zeigt der Explorer, wie viele Partien einer Stellung schnell gespielt wurden.

🔍 [Details: wie die App rechnet](FIDE-Partien-Details)

➡️ [Eröffnungen erkunden](Eroeffnungen-erkunden)
