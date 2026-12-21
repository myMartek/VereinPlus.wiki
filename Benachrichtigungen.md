# Benachrichtigungen zum Spieltag

Seit Version 2.9 holt der [Sync-Dienst](Synchronisierung) Spielpläne und Ergebnisse selbst und sagt Bescheid, wenn etwas da ist. Das gibt es nur mit Synchronisierung.

## Was der Sync-Dienst von selbst macht

- **Zweimal am Tag**, um 5 und um 23 Uhr, holt er Spielpläne, Tabellen und Spielberichte beim Verband, genau wie der Knopf **Aktualisieren**. Alle Geräte haben den neuen Stand sofort.
- **Am Spieltag** prüft er ab Spielbeginn alle 5 Minuten, aber nur die Ligen, die an diesem Tag spielen. Ist bis Mitternacht nicht alles gemeldet, schaut er an den nächsten drei Tagen stündlich von 8 bis 22 Uhr nach.
- **Neue Einzelergebnisse** übernimmt er gleich in eure Daten.
- **Abweichende Ergebnisse** übernimmt er nicht. Steht ein Ergebnis beim Verband anders als bei euch, wartet er, bis jemand bestätigt, siehe unten.

Abschalten lässt sich das für den ganzen Verein unter **Einstellungen › Verein › Spielpläne automatisch abrufen**. Der Knopf **Aktualisieren** bei den Spielplänen funktioniert weiter wie bisher.

## Nachrichten einschalten

Unter **Einstellungen › Benachrichtigungen** stehen eure Mannschaften, jeweils mit zwei Schaltern:

| Schalter | Wann | Beispiel |
|---|---|---|
| **Spieltag komplett** | Alle Begegnungen der Liga an diesem Tag haben ein Ergebnis | *Starkenburgliga · Runde 5 komplett* – 5:3 gegen SK Neudorf 1. Ein Platz nach oben – jetzt Platz 3! |
| **Unser Ergebnis** | Der Endstand eurer Begegnung ist gemeldet | *1. Mannschaft 4,5:3,5 gegen SK Neudorf 1* – Sieg! 3 Siege, 3 Remis, 2 Niederlagen |

- **Alle Mannschaften** schaltet beides für jede Mannschaft ein, auch für künftige; praktisch für Mannschaftsführer und Vorstand.
- Die Schalter gelten **nur für dieses Gerät**: Auf dem iPhone an, auf dem iPad aus geht.
- Verlegte Begegnungen zählen beim Spieltag nicht mit; die Nachricht nennt sie („1 Spiel verlegt“).
- Ändert sich ein Endstand nachträglich, kommt bis zu 7 Tage danach eine zweite Nachricht mit „Korrigiert:“.
- **Antippen** öffnet die Spielpläne dieser Mannschaft.

**iPhone und iPad:** Beim ersten Einschalten fragt iOS, ob die App Mitteilungen schicken darf. Die Nachrichten kommen als Push-Nachricht, auch wenn die App geschlossen ist.

**Android:** Beim ersten Einschalten fragt Android (ab Version 13), ob die App Mitteilungen schicken darf. Die Nachrichten kommen über Google als Push-Nachricht, auch wenn die App geschlossen ist.

**Mac und Windows:** Die Nachricht erscheint als Mitteilung des Systems, solange die App läuft.

<!-- app: ergebnisse.bearbeiten -->
## Abweichende Ergebnisse bestätigen

Wer das Recht **Ergebnisse eintragen** hat, sieht bei den Spielplänen den Hinweis **„2 Ergebnisse weichen vom Verband ab – prüfen“**. Dort steht für jedes Einzelergebnis, was bei euch steht und was beim Verband:

- **Übernehmen** ersetzt euren Eintrag durch den Stand des Verbands.
- **Verwerfen** behält euren Eintrag. Dieselbe Abweichung kommt dann nicht wieder; ändert der Verband erneut etwas, schon.
- **Später** lässt alles offen.

Dazu kommt eine Nachricht, sobald du Benachrichtigungen eingeschaltet hast (Schalter **Abweichende Ergebnisse**, von Anfang an an).

🔍 [Details: wie die App rechnet](Benachrichtigungen-Details)

➡️ [Synchronisierung](Synchronisierung)
