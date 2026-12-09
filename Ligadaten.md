# Woher die Ligadaten kommen

Spielpläne, Tabellen und Spielberichte liest die App bei den Ergebnisdiensten der Landesverbände. Die Verbände nutzen unterschiedliche Systeme. Die Karte zeigt, wo die App die Ligen schon lesen kann (Stand Dezember 2026).

<img src="images/ligen-karte.png" width="560" alt="Deutschlandkarte: wo die App Ligadaten lesen kann">

**Grün:** läuft. **Gelb:** für diese Bezirke haben wir keinen Ergebnisdienst gefunden, den die App lesen kann (Südwestfalen, Bezirk München, Niederbayern). **Rot:** der Verband sperrt das automatische Lesen, die Freigabe ist angefragt (Pfalz und Rheinhessen). Hamburg ist gestreift: die Landesliga geht, die Hamburger Mannschaftsmeisterschaft noch nicht.

In allen Verbänden kommen die Bundesligen und die Frauenligen dazu, ebenso die Oberligen, die nicht im System des Landesverbands stehen (etwa die Oberliga Ost für Sachsen). Sie stehen im Ergebnisdienst des Deutschen Schachbunds. Die [DWZ](DWZ) kommt für alle Verbände aus dem Download des Deutschen Schachbunds.

## Je Landesverband

| Landesverband | Quelle | Stand |
|---|---|---|
| Baden, Hessen, Württemberg, Sachsen | nuLiga; Bundesligen, Frauenligen und (Sachsen) Oberliga Ost im DSB-Ergebnisdienst | alle Ligen, mit Mannschaftsmeldungen und Spielstätten |
| Bayern | Ligamanager des Bayerischen Schachbunds; Oberliga und Landesligen im DSB-Ergebnisdienst | alles außer dem **Bezirk München** und **Niederbayern**, die eigene Seiten haben |
| Berlin | Chess League Manager des Berliner Schachverbands | alle Ligen |
| Brandenburg | schachligen.de | alle Ligen auf Landesebene |
| Bremen, Mecklenburg-Vorpommern, Saarland, Sachsen-Anhalt, Schleswig-Holstein, Thüringen | Chess League Manager des Verbands | alle Ligen |
| Hamburg | Landesliga im DSB-Ergebnisdienst | die **Hamburger Mannschaftsmeisterschaft** noch nicht: Freigabe beim Verband angefragt |
| Niedersachsen | Ligensystem des Niedersächsischen Schachverbands; Bezirke Lüneburg und Oldenburg-Ostfriesland im Chess League Manager | alle Ligen |
| Nordrhein-Westfalen | Landesebene im DSB-Ergebnisdienst; Ruhrgebiet, Niederrhein und Mittelrhein im Chess League Manager; Ostwestfalen-Lippe und Münsterland auf ergebnisdienst.net | alles außer **Südwestfalen**, für das es keinen lesbaren Dienst gibt |
| Rheinland-Pfalz | Rheinland (Trier, Rhein-Nahe) auf ergebnisdienst.net | **Pfalz** und **Rheinhessen** noch nicht: Freigabe beim Schachbund Rheinland-Pfalz angefragt |

Was die App je Liga bekommt, hängt vom Dienst ab: Tabelle, Spielplan und Spielberichte mit den Brettern überall. Spielstätten und Mannschaftsmeldungen nur, wo der Dienst sie zeigt; ergebnisdienst.net etwa nennt keine.

## Was die App dafür braucht

- **Vereinsnummer und Landesverband** in den [Einstellungen](Einstellungen#verein). Am einfachsten über **Verein suchen**.
- **Den Vereinsnamen, wie ihn der Verband schreibt.** Der DSB-Ergebnisdienst (also auch die Bundesligen), der bayerische Ligamanager und schachligen.de nennen keine Vereinsnummer. Die App erkennt den Verein dort am Namen und prüft, ob die Aufstellungen zu euren Mitgliedern passen. **Verein suchen** übernimmt den richtigen Namen.

## Wie oft die App liest

Die App liest nur öffentliche Seiten und ändert nichts. Damit die ehrenamtlich betriebenen Dienste nicht belastet werden:

- Vereinslisten, Mannschaftsseiten und Spielstätten holt sie höchstens **einmal pro Woche** neu.
- Zwischen zwei Abrufen beim selben Dienst wartet sie kurz.
- Am Spieltag holt der [Sync-Dienst](Synchronisierung) nur die Ergebnisseiten der Ligen, die an diesem Tag spielen.
