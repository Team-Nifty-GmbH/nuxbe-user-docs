# Seriennummern

Eine Seriennummer kennzeichnet ein einzelnes Exemplar eines Produkts, zum Beispiel einen Akkuschrauber. Nuxbe speichert zu jeder Seriennummer das Produkt, die Hersteller-Seriennummer und die Adressen, an die das Exemplar gegangen ist.

## Übersicht

1. Navigieren Sie zu **Produkte > Seriennummern**.

   ![Liste der Seriennummern mit Produkt Akku-Bohrschrauber BS 18, markiert die Schaltfläche Neu](../screenshots/282-seriennummern-liste.jpg)

2. Die Tabelle zeigt diese Spalten:
   - **ID**
   - **Avatar**: das Bild des Produkts
   - **Produkt**
   - **Seriennummer**
   - **Kontakte**: die Adressen, denen die Seriennummer zugeordnet ist, mit Menge

Suche, Filter und Sortierung funktionieren wie in allen Tabellen, siehe [Tabellen](../15-tabellen/0-index.md).

## Wie Seriennummern entstehen

Seriennummern entstehen auf zwei Wegen:

- **Beim Buchen von Bestand.** Führt ein Produkt Seriennummern, fragt der Dialog **Neue Bestandsbuchung** im Reiter **Lagerbestand** zusätzlich nach Seriennummernbereich, Seriennummer und Hersteller-Seriennummer. Mit jeder Buchung legt Nuxbe die Seriennummer an. Siehe [Lagerbestand](4-lagerbestand.md).
- **Von Hand in der Seriennummernliste**, etwa für Geräte, die ein Kunde schon besitzt.

Ob ein Produkt Seriennummern führt, wird beim Anlegen des Produkts über Import oder Schnittstelle festgelegt. In der Produktmaske gibt es dafür keinen Schalter.

## Seriennummer von Hand anlegen

1. Klicken Sie in **Produkte > Seriennummern** auf **Neu**.
2. Füllen Sie den Dialog aus:
   - **Produkt** (Pflicht). Variantenprodukte mit aktiven Varianten stehen nicht zur Auswahl, nur die Varianten selbst.
   - **Seriennummer**
   - **Hersteller-Seriennummer**
   - **Hersteller-Seriennummer verwenden**: übernimmt die Hersteller-Seriennummer als Seriennummer
   - **Einkaufspreis**
   - **Adresse** (Pflicht): der Kunde, bei dem das Exemplar ist
   - **Menge**: vorbelegt mit 1
3. Klicken Sie auf **Speichern**.

![Dialog zum Anlegen einer Seriennummer für Akku-Bohrschrauber BS 18 mit Adresse Schreinerei Weißhaupt](../screenshots/287-seriennummer-anlegen.jpg)

Nuxbe legt dabei im Standardlager eine Bestandsbuchung mit Menge 0 an. Der Lagerbestand ändert sich also nicht.

> **Hinweis:** In Version 1.22.1 schließt **Abbrechen** diesen Dialog nicht. Laden Sie die Seite neu, wenn Sie ohne Speichern abbrechen möchten.

## Seriennummer ansehen

Klicken Sie in der Liste auf eine Zeile. Die Detailseite zeigt oben Produkt und Seriennummer und hat zwei Reiter:

- **Allgemein**: die **Seriennummer**, darunter **Kunde** und **Menge** für jede zugeordnete Adresse sowie der Bereich **Dateien** für Rechnungen, Fotos oder Prüfberichte zu diesem Exemplar
- **Kommentare**

![Detailseite der Seriennummer BS18-00009 mit Kunde Bäckerei Müller und Menge 1](../screenshots/288-seriennummer-detail.jpg)

Über **Bearbeiten** ändern Sie die Seriennummer.

> **Hinweis:** In Version 1.22.1 zeigt die Seite nach **Speichern** eine Fehlermeldung. Die Änderung ist trotzdem gespeichert; laden Sie die Seite neu.

## Seriennummernbereiche

Fortlaufende Nummern mit Präfix und Länge legen Sie unter [Einstellungen > Seriennummernbereiche](../14-einstellungen/40-seriennummernbereiche.md) an. Bereiche, die einem Produkt zugeordnet sind, bietet der Dialog **Neue Bestandsbuchung** im Feld **Seriennummernbereich** an.

## Weiterführende Themen

- [Lagerbestand](4-lagerbestand.md)
- [Produktdetails](3-produkt-detail.md)
- [Seriennummernbereiche](../14-einstellungen/40-seriennummernbereiche.md)
