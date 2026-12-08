# FIDE-Partien und Gegnerprofil: Details

Diese Seite ergänzt [FIDE-Partien und Gegnerprofil](FIDE-Partien) für alle, die genauer wissen wollen, wie die App rechnet.

## Welche Spieler zählen

Der Sync-Dienst geht von euren Spielplänen aus:

1. Er nimmt alle Ligen, in denen eure Mannschaften spielen.
2. Daraus alle Mannschaften aus Tabelle und Begegnungen („spielfrei“ zählt nicht) und deren Vereine.
3. Zu diesen Vereinen holt er die Spielerliste aus der DWZ-Datei des Schachbunds – alle gemeldeten Spieler des Vereins, nicht nur die Aufstellung.
4. Gesucht werden nur Spieler **mit FIDE-ID**. Ohne FIDE-ID gibt es keine Partien.

Nach jedem Abruf der Spielpläne erfährt der Dienst, welche Vereine dazugehören. Kommt ein Verein neu dazu, holt er dessen Spielerliste und durchsucht die vorhandenen Partien noch einmal.

## So werden Partien zugeordnet

Jede Seite einer Partie (Weiß und Schwarz) wird einzeln geprüft:

| Steht in der Partie … | dann gilt |
|---|---|
| eine FIDE-ID | Nur die ID zählt. Gehört sie keinem gesuchten Spieler, passt die Seite nicht – auch wenn der Name stimmt. |
| keine FIDE-ID, aber Name und Elo | Der Name muss passen und die Elo höchstens **200 Punkte** von der Elo des Spielers abweichen. |
| keine FIDE-ID und keine Elo | Die Seite wird nicht zugeordnet. |

Beim Namensvergleich zählen nur Buchstaben und das Komma: Groß- und Kleinschreibung, Leerzeichen und Akzente sind egal, „ä“ gilt wie „ae“, „ß“ wie „ss“. „Müller, Jörg“ passt also zu „Mueller,Joerg“. Passen Name und Elo auf **mehr als einen** Spieler, wird die Partie keinem zugeordnet.

Eine Partie bleibt, wenn mindestens eine Seite passt.

## Die beiden Quellen

| | LumbrasGigabase | Übertragungen auf Lichess |
|---|---|---|
| Abruf | neueste Datei, wenn sie sich geändert hat | alle Monatsdateien; die zwei jüngsten werden auf Änderungen geprüft |
| Bedenkzeit | meist nicht angegeben | angegeben |
| Einschränkung | – | nur normales Schach ab Grundstellung, nur Partien mit Zügen |

Der Dienst prüft beide Quellen **zwei Minuten nach seinem Start** und dann **einmal pro Woche**. Die Spielerlisten holt er dabei neu, wenn sie älter als sechs Tage sind.

## Doppelte Partien

- **In einer Quelle** zählt jede Partie einmal. Bei Lichess erkennt der Dienst sie an der Adresse der Partie, sonst an Datum, Spielern und Zügen.
- **Zwischen den Quellen** hat die LumbrasGigabase Vorrang. Eine Lichess-Partie fällt weg, wenn dort schon eine Partie mit demselben Datum, denselben Spielern und denselben ersten 20 Halbzügen steht.

## Bedenkzeit einordnen

Die App rechnet die Bedenkzeit in **Minuten je Spieler für 60 Züge** um: Grundzeit plus Zuschlag in Sekunden (60 Züge × Zuschlag ergibt den Zuschlag in Minuten).

| Ergebnis | Einordnung |
|---|---|
| höchstens 10 Minuten | Blitz |
| über 10, unter 60 Minuten | Schnellschach |
| ab 60 Minuten | klassisch |

Beispiele: 3+2 ergibt 5 → Blitz. 15+10 ergibt 25 → Schnellschach. 90+30 ergibt 120 → klassisch. Zahlen ab 180 liest die App als Sekunden, „5400+30“ ist also 90+30.

Die Reihenfolge der Quellen:

1. **Angabe der Bedenkzeit** in der Partie.
2. Fehlt sie: **Uhrzeiten der ersten beiden Züge**. Die größere ist etwa die Grundzeit, die Partie zeigt dann „ca. 90 min“.
3. Lässt sich nichts lesen: der **Turniername**. Blitz bei „Blitz“, „Bullet“, „Lightning“ oder „Armageddon“; Schnellschach bei „Rapid“, „Schnell“, „Quickplay“, „Active Chess“ oder „Semi-Rapid“. Blitz wird zuerst geprüft.
4. Sonst: „Bedenkzeit unbekannt, vermutlich klassisch“.

## Kennzahlen im Profil

- **Zeitraum:** ältestes bis jüngstes bekanntes Jahr, etwa „2019 – 2026“.
- **Quote:** Punkte geteilt durch Partien mit Ergebnis, in Prozent. Partien ohne Ergebnis („*“) zählen bei den Partien mit, nicht bei der Quote.
- Die Partienliste steht **neueste zuerst**.

## Auf dem Gerät

- Jedes Gerät lädt den ganzen Stand des Vereins in eine eigene Datei. Sie liegt nicht im Datenordner und kommt nicht ins Backup.
- **Beim Start oder Verbinden** holt die App neu, wenn ihr Stand älter als 12 Stunden ist. Solange sie verbunden ist, fragt sie **stündlich**, ob es Neues gibt.
- Unveränderte Daten werden nicht noch einmal übertragen; der Dienst antwortet dann nur kurz.
- Ohne Netz arbeitet die App mit dem letzten Stand.
- **Meldest du das Gerät vom Verein ab**, löscht die App die Partien.

## Beispiel

Für den SC Musterstadt spielt die 1. Mannschaft in einer Liga mit dem SK Neudorf. Erika Beispiel vom SK Neudorf hat eine FIDE-ID und Elo 1850. Eine Partie aus einem Open ohne FIDE-ID, mit „Beispiel, Erika“ und Elo 1790, wird ihr zugeordnet: Der Name passt, die Elo liegt 60 Punkte daneben.

⬅️ Zurück zu [FIDE-Partien und Gegnerprofil](FIDE-Partien)
