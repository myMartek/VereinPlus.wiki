# Stellung analysieren

Im [Explorer](Eroeffnungen-erkunden) und beim Durchspielen einer Partie bewertet die Schach-Engine **Stockfish** die Stellung.

![Analyse am Desktop](images/analyse.jpg)

## Einschalten

1. **Stellung analysieren** anklicken.
2. **Beim ersten Mal** fragt die App, ob sie Stockfish laden darf: etwa 1,9 MB von GitHub, freie Software unter GPL-3.0. Die App prüft die Datei an einer festen Prüfsumme und speichert sie auf dem Gerät.
3. **Ab dem zweiten Mal** startet die Analyse ohne Rückfrage.

Die Analyse **bleibt an** und rechnet jede neue Stellung mit, bis du **Analyse beenden** wählst oder die Ansicht verlässt.

## Was sie zeigt

- **Bewertung** aus Sicht von Weiß: „+0,37“ heißt Weiß steht etwas besser (in Bauerneinheiten), „#3“ heißt Matt in drei Zügen.
- **Tiefe:** wie weit Stockfish vorausgerechnet hat; die Analyse hört bei Tiefe 22 auf.
- **Die drei besten Fortsetzungen** in deutscher Schreibweise.
- **Grüner Pfeil** auf dem Brett: der beste Zug.

Im Explorer zieht ein Klick auf eine Fortsetzung deren ersten Zug.

![Analyse auf dem iPhone](images/ios-analyse.jpg)

Stockfish läuft vollständig auf dem Gerät. Die App nutzt die kleine „Lite“-Version; sie ist schwächer als das volle Stockfish, aber weit stärker als jeder Mensch.

🔍 [Details: wie die App rechnet](Stellung-analysieren-Details)

➡️ [Einstellungen und Updates](Einstellungen)
