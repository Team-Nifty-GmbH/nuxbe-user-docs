# Zahlungsläufe

Im Bereich **Zahlungsläufe** fassen Sie mehrere Lastschriften oder Überweisungen zu einem Sammellauf zusammen. Der Zahlungslauf erzeugt eine SEPA-XML-Datei, die Sie bei Ihrer Bank hochladen können, um alle enthaltenen Zahlungen in einem Durchgang auszuführen.

## Übersicht

1. Navigieren Sie zu **Buchhaltung > Zahlungsläufe**.

   ![Zahlungslaufliste](../screenshots/31-zahlungslaeufe-liste.png)

2. Die Tabelle zeigt alle Zahlungsläufe mit Status, Typ und Anzahl der enthaltenen Zahlungen.

## Typen von Zahlungsläufen

| Typ | Beschreibung |
|---|---|
| **Lastschrift-Lauf** | Fasst mehrere SEPA-Lastschrifteinzüge zusammen |
| **Überweisungs-Lauf** | Fasst mehrere SEPA-Überweisungen zusammen |

## Status eines Zahlungslaufs

| Status | Bedeutung |
|---|---|
| **Offen** | Der Zahlungslauf wurde erstellt, es können noch Zahlungen hinzugefügt oder entfernt werden |
| **In Bearbeitung** | Der Zahlungslauf wird verarbeitet |
| **Abgeschlossen** | Der Zahlungslauf wurde ausgeführt und die SEPA-Datei wurde erzeugt |

## Neuen Zahlungslauf erstellen

Einen Zahlungslauf legen Sie aus der Liste der offenen Belege an.

1. Navigieren Sie zu **Buchhaltung > Überweisung** oder **Buchhaltung > Lastschrift**.
2. Markieren Sie die Belege, die in den Lauf sollen.
3. Öffnen Sie das Menü der markierten Zeilen und klicken Sie auf **Zahlungslauf erstellen**.
4. Prüfen Sie die [Zahlungslauf-Vorschau](9-zahlungslauf-vorschau.md) und klicken Sie dort auf **Zahlungslauf erstellen**.

Nuxbe fasst die Belege je Empfänger zu Positionen zusammen und verrechnet offene Gutschriften. Siehe [Verrechnung im Zahlungslauf](10-verrechnung-im-zahlungslauf.md).

## Zahlungslauf prüfen und ausführen

1. Klicken Sie beim gewünschten Zahlungslauf auf **Bearbeiten**.
2. Der Dialog zeigt jede Position mit Empfänger, IBAN und Betrag, darunter ihre Belege. Mit **Löschen** nehmen Sie einen Beleg heraus, mit **Anzeigen** öffnen Sie ihn.

   ![Dialog Zahlungslauf ausführen mit Positionen und Belegen](../screenshots/240-zahlungslauf-ausfuehren-positionen.jpg)

3. Wählen Sie das **Konto** und das **Ausführungsdatum**.
4. Klicken Sie auf **Zahlungslauf ausführen**.

## SEPA-XML-Datei exportieren

Nach dem Ausführen des Zahlungslaufs wird eine SEPA-XML-Datei erzeugt. Diese Datei können Sie herunterladen und im Online-Banking Ihrer Bank hochladen, um die Zahlungen auszuführen.

1. Öffnen Sie den abgeschlossenen Zahlungslauf.
2. Klicken Sie auf **SEPA-Datei herunterladen**.
3. Laden Sie die XML-Datei im Online-Banking Ihrer Bank hoch.

## Historie

Alle durchgeführten Zahlungsläufe werden mit Datum, Typ, Anzahl der Zahlungen und Gesamtbetrag gespeichert. So können Sie jederzeit nachvollziehen, welche Zahlungen in welchem Lauf enthalten waren.

## Weiterführende Themen

- [Zahlungslauf-Vorschau](9-zahlungslauf-vorschau.md) - Zahlungen vor dem Ausführen im Detail prüfen
- [Verrechnung im Zahlungslauf](10-verrechnung-im-zahlungslauf.md): Gutschriften mit Rechnungen verrechnen
- [Lastschriften](6-lastschriften.md) - Einzelne Lastschriften verwalten
- [Überweisungen](7-ueberweisungen.md) - Einzelne Überweisungen verwalten
- [Buchhaltung](0-index.md) - Zurück zur Buchhaltungsübersicht
