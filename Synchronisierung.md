# Synchronisierung

Ohne Synchronisierung bleiben alle Daten auf dem einen Gerät. Mit ihr arbeiten mehrere Personen und Geräte mit denselben Vereinsdaten: Eine Änderung am Vereinsrechner steht Sekunden später auf dem iPhone des Mannschaftsführers.

Die Daten liegen dafür auf einem **Sync-Dienst**. Jedes Gerät behält zusätzlich eine vollständige eigene Kopie und arbeitet auch offline weiter; Änderungen gehen raus, sobald es wieder Netz hat.

Alles dazu steht unter **Einstellungen → Synchronisierung**.

<!-- app: sync.verwalten -->
## Den Verein anlegen (einmal)

Der erste, meist der Vorstand oder wer die Mitgliederliste führt, legt den Verein auf dem Sync-Dienst an:

1. **Einstellungen → Synchronisierung** öffnen und **Synchronisierung für unseren Verein zum ersten Mal einrichten** wählen.
2. Vereinsname und eigenen Namen eintragen, dann **Einrichten**.
3. **Alle Daten dieses Rechners werden hochgeladen.** Dieser Rechner sollte also den vollständigen, aktuellen Stand haben. Wer den Verein anlegt, ist der erste **Admin**.

## Weitere Personen und Geräte dazuholen

1. Auf dem neuen Gerät **Einstellungen → Synchronisierung** öffnen. Unter „Mit meinem Verein verbinden“ steht von selbst ein **6-stelliger Code**.
2. Ein Admin gibt den Code an seinem Gerät unter **Code bestätigen** ein und wählt, wer es ist:
   - ein **Vereinsmitglied** (dann mit seinem Mitgliedseintrag verknüpft),
   - jemand **ohne Mitgliedschaft**,
   - ein **weiteres Gerät** eines vorhandenen Nutzers.
3. Das neue Gerät übernimmt die Daten des Vereins und ist verbunden. Was vorher auf ihm lag, legt die App als Sicherung im Ordner „backups“ ab.

Ein eigenes zweites Gerät kann jeder Nutzer auch selbst bestätigen; es bekommt dieselben Rechte. Neue Personen nimmt nur ein Admin auf.

<!-- app: sync.ansehen, sync.verwalten -->
## Rechte: Berechtigungsgruppen

Was jemand sehen und ändern darf, regeln **Berechtigungsgruppen**:

- **Admin** hat immer alle Rechte und lässt sich nicht ändern. Diese Gruppe wird nur von Hand an einzelne Nutzer vergeben.
- **Alles lesen** sieht alles, was ein Admin sieht, auch die Nutzer und Gruppen, ändert aber nichts. Die Wiederherstellungsschlüssel anderer bleiben verborgen. Auch diese Gruppe ist fest.
- **Vorstand** und **Mitglied** sind vorgegeben und lassen sich anpassen.
- Weitere Gruppen legt ein Admin unter **Neue Gruppe** an, etwa „Mannschaftsführer“. **Kopieren** legt eine neue Gruppe mit denselben Rechten an. **Löschen** entfernt eine Gruppe, die niemand mehr nutzt; die festen Gruppen und „Mitglied“ bleiben.

Jede Gruppe hat zwei Arten von Rechten:

| Rechte | Bedeutung |
|---|---|
| **Seiten** | Je Seite ein Recht: Übersicht, Mitglieder, DWZ, Mannschaftskämpfe, Statistiken, Spielpläne, Kalender, Ehrungen, Listen & Druck, Import. Ohne Recht fehlt die Seite; fehlen alle Seiten einer Gruppe, fehlt auch ihre Überschrift. Immer erreichbar sind Nächstes Spiel, Für mich, FIDE-Partien, die Anleitung und die Einstellungen. |
| Alle Mitgliederdaten sehen | Sonst nur aktive und passive Mitglieder mit den Angaben der Mitgliederliste |
| Mitglieder anlegen, ändern und löschen | Auch Import und Übernahme aus der DWZ-Liste |
| DWZ beim Schachbund abrufen | Ändert nur die DWZ-Angaben |
| Ergebnisse eintragen, importieren und abrufen | Einzelergebnisse der Mannschaftskämpfe |
| Spielpläne und Ligadaten aktualisieren | Abruf beim Verband |
| Eigene Zu- und Absage eintragen | Im Planer nur die eigene Zeile; dafür muss der Nutzer mit seinem Mitglied verknüpft sein |
| Zu- und Absagen für alle eintragen | Etwa für Mannschaftsführer |
| Spieltage vollständig planen | Brettzahl und Notiz, dazu Zu- und Absagen |
| Termine anlegen und ändern | Eigene Termine im Kalender |
| Vereinseinstellungen ändern | Vereinsdaten, Logo, Funktionen, Leistungszahl |
| Nutzer und Berechtigungsgruppen ansehen | Nur lesen |
| Nutzer und Berechtigungsgruppen verwalten | Nutzer aufnehmen und entfernen, Gruppen pflegen, Backups für alle zurückspielen |

Ist ein Nutzer mit einem Mitgliedseintrag verknüpft, bekommt er seine Gruppe über die **Funktionen** dieses Mitglieds: Unter **Einstellungen → Funktionen im Verein** hängt an jeder Funktion eine Gruppe. Wird jemand Kassenwart, hat er damit automatisch die passenden Rechte. Hat jemand mehrere Funktionen, zählen die Rechte aller ihrer Gruppen zusammen. Wer keine Funktion mit eigener Gruppe hat, bekommt die **Standardgruppe**, die dort ebenfalls einstellbar ist. Eine Gruppe von Hand geht vor.

Wird das verknüpfte Mitglied auf „abgemeldet“ gesetzt oder gelöscht, verliert der Nutzer den Zugang von selbst. Eine Gruppe von Hand gibt ihn zurück.

Wer „Alle Mitgliederdaten sehen“ nicht hat, bekommt nur aktive und passive Mitglieder mit den Angaben der Mitgliederliste aufs Gerät. Der Sync-Dienst prüft jede Änderung selbst gegen die Rechte; eine veränderte App kommt daran nicht vorbei.

<!-- app: sync.ansehen, sync.verwalten -->
## Nutzer verwalten

Admins sehen unter **Einstellungen → Synchronisierung** die Liste aller Nutzer (wer „Nutzer und Berechtigungsgruppen ansehen“ hat, ebenfalls, aber nur lesend) mit **Mitglied im Verein**, **Gruppe** („Aus Funktion“ oder von Hand), Rechten und Zahl der Geräte. Je Nutzer:

- **Umbenennen**: nur für Nutzer ohne verknüpftes Mitglied, etwa „Laptop Vorstand“ oder einen Helfer. Verknüpfte Nutzer heißen wie ihr Mitglied.
- **Schlüssel**: den Wiederherstellungsschlüssel anzeigen und weitergeben. Auf iPhone und Android lässt sich in der Nutzer-Detailseite auch ein neuer erzeugen.
- **Entfernen**: Alle Geräte dieses Nutzers verlieren sofort den Zugang.

Ist bei manchen Nutzern eine Gruppe von Hand gesetzt, die sich ohnehin aus der Funktion ergibt, bietet die App an, diese **unnötigen Überschreibungen aufzuheben**. Die Nutzer behalten ihre Rechte, bekommen sie aber künftig aus ihrer Funktion.

## Zustand und Abmelden

Oben in **Einstellungen → Synchronisierung** stehen der **Zustand** (etwa „Verbunden, alles abgeglichen“), **Angemeldet als** und die eigenen Rechte. **Jetzt abgleichen** holt sofort den neuesten Stand.

**Abmelden …** trennt das Gerät jederzeit vom Verein. Die Daten bleiben auf dem Gerät, es gleicht nur nicht mehr ab. Dein Zugang beim Verein bleibt dabei bestehen; ganz weg ist er erst mit [Zugang löschen](#zugang-oder-verein-löschen).

Wartet ein neues Gerät auf die Bestätigung, erscheint nach Ablauf von selbst ein neuer Code; **Neuer Code** holt sofort einen.

## Zugang oder Verein löschen

Ganz unten in **Einstellungen → Synchronisierung** steht **Zugang löschen**, auf Desktop, iPhone und Android.

- **Zugang löschen …** löscht dich beim Sync-Dienst: deinen Zugang, alle deine Geräte, dein [Kalender-Abo](Kalender#kalender-abonnieren) und deine privaten Einträge. Die Admins sehen dich danach nicht mehr in der Nutzerliste, dein Wiederherstellungsschlüssel gilt nicht mehr. Die Vereinsdaten auf deinem Gerät bleiben, die App arbeitet allein weiter. Um wieder mitzumachen, brauchst du einen neuen Code von einem Admin.
  - Bist du der **einzige Nutzer**, wird dabei der ganze Verein beim Sync-Dienst gelöscht.
  - Bist du der **einzige Admin** und es gibt noch andere Nutzer, geht das erst, wenn ein anderer Nutzer die Gruppe **Admin** hat, oder du löschst den ganzen Verein.
- **Verein aus der Synchronisierung löschen …** (nur Admins) löscht alles, was der Verein beim Sync-Dienst hat: Mitglieder, Termine, Planung, Ergebnisse, alle Nutzer und ihre Geräte. Zur Bestätigung den Namen des Vereins eingeben. Alle Geräte werden sofort abgemeldet; was auf ihnen liegt, bleibt dort.

<img src="images/ios-zugang-loeschen.jpg" width="300" alt="Zugang löschen auf dem iPhone">

Beides lässt sich nicht rückgängig machen. Beim Sync-Dienst verschwinden die Daten sofort. Nur Sicherungen, die der Betreiber des Dienstes vorher angelegt hat, können sie noch enthalten.

## Private Daten

Manches gilt nur für eine Person: etwa **an welchem Brett ich spiele** oder welchen Gegner ich mir angesehen habe. Diese Einträge gehen nur an die **eigenen Geräte**. Auch Admins sehen sie nicht.

## Wiederherstellungsschlüssel

Geht das letzte Gerät eines Nutzers verloren, holt der **Wiederherstellungsschlüssel** den Zugang zurück. Er steht unter **Einstellungen → Synchronisierung**; am besten in einem Passwortmanager ablegen. Auf dem neuen Gerät **Mit Wiederherstellungsschlüssel anmelden** wählen (ganz unten, solange es nicht verbunden ist) und den Schlüssel eingeben. Ein Admin kann den Schlüssel ebenfalls anzeigen und weitergeben. **Neuen Schlüssel erzeugen …** macht den alten ungültig.

<!-- app: sync.verwalten -->
## Welcher Sync-Dienst?

Die App spricht mit dem Sync-Dienst, der in ihr hinterlegt ist. Ein Verein, der seinen **eigenen Dienst** betreiben will, baut die App mit seiner Adresse selbst, siehe [Sync-Dienst betreiben](Sync-Dienst-betreiben).

➡️ [Übersicht](Uebersicht)
