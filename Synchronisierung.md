# Synchronisierung

Ohne Synchronisierung bleiben alle Daten auf dem einen Gerät. Mit ihr arbeiten mehrere Personen und Geräte mit denselben Vereinsdaten: Eine Änderung am Vereinsrechner steht Sekunden später auf dem iPhone des Mannschaftsführers.

Die Daten liegen dafür auf einem **Sync-Dienst**. Jedes Gerät behält zusätzlich eine vollständige eigene Kopie und arbeitet auch offline weiter; Änderungen gehen raus, sobald es wieder Netz hat.

Alles dazu steht unter **Einstellungen → Synchronisierung**.

## Den Verein anlegen (einmal)

Der erste, meist der Vorstand oder wer die Mitgliederliste führt, legt den Verein auf dem Sync-Dienst an:

1. **Einstellungen → Synchronisierung** öffnen und **Synchronisierung für unseren Verein zum ersten Mal einrichten** wählen.
2. Vereinsname und eigenen Namen eintragen, dann **Einrichten**.
3. **Alle Daten dieses Rechners werden hochgeladen.** Dieser Rechner sollte also den vollständigen, aktuellen Stand haben. Wer den Verein anlegt, ist der erste **Admin**.

## Weitere Personen und Geräte dazuholen

1. Auf dem neuen Gerät **Mit meinem Verein verbinden** wählen. Es zeigt einen **6-stelligen Code**.
2. Ein Admin gibt den Code an seinem Gerät unter **Code bestätigen** ein und wählt, wer es ist:
   - ein **Vereinsmitglied** (dann mit seinem Mitgliedseintrag verknüpft),
   - jemand **ohne Mitgliedschaft**,
   - ein **weiteres Gerät** eines vorhandenen Nutzers.
3. Das neue Gerät übernimmt die Daten des Vereins und ist verbunden. Was vorher auf ihm lag, legt die App als Sicherung im Ordner „backups“ ab.

Ein eigenes zweites Gerät kann jeder Nutzer auch selbst bestätigen; es bekommt dieselben Rechte. Neue Personen nimmt nur ein Admin auf.

## Rechte: Berechtigungsgruppen

Was jemand sehen und ändern darf, regeln **Berechtigungsgruppen**:

- **Admin** hat immer alle Rechte und lässt sich nicht ändern. Diese Gruppe wird nur von Hand an einzelne Nutzer vergeben.
- Eine feste Gruppe **sieht alles, was ein Admin sieht, ändert aber nichts**.
- Weitere Gruppen legt ein Admin selbst an, etwa „Mannschaftsführer“ mit dem Recht, Aufstellungen zu planen.

Ist ein Nutzer mit einem Mitgliedseintrag verknüpft, bekommt er seine Gruppe über die **Funktionen** dieses Mitglieds: Unter **Einstellungen → Funktionen im Verein** hängt an jeder Funktion eine Gruppe. Wird jemand Kassenwart, hat er damit automatisch die passenden Rechte. Eine Gruppe von Hand geht vor.

Wer „Alle Mitgliederdaten sehen“ nicht hat, bekommt nur aktive und passive Mitglieder mit den Angaben der Mitgliederliste aufs Gerät. Der Sync-Dienst prüft jede Änderung selbst gegen die Rechte; eine veränderte App kommt daran nicht vorbei.

## Private Daten

Manches gilt nur für eine Person: etwa **an welchem Brett ich spiele** oder welchen Gegner ich mir angesehen habe. Diese Einträge gehen nur an die **eigenen Geräte**. Auch Admins sehen sie nicht.

## Wiederherstellungsschlüssel

Geht das letzte Gerät eines Nutzers verloren, holt der **Wiederherstellungsschlüssel** den Zugang zurück. Er steht unter **Einstellungen → Synchronisierung**; am besten in einem Passwortmanager ablegen. Ein Admin kann ihn ebenfalls anzeigen und weitergeben. Ein neuer Schlüssel macht den alten ungültig.

## Welcher Sync-Dienst?

Die App spricht mit dem Sync-Dienst, der in ihr hinterlegt ist. Ein Verein, der seinen **eigenen Dienst** betreiben will, baut die App mit seiner Adresse selbst, siehe [Sync-Dienst betreiben](Sync-Dienst-betreiben).

➡️ [Übersicht](Uebersicht)
