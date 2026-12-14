# Lagerbestand

Den Bestand eines Produkts sehen und buchen Sie im Reiter **Lagerbestand** der Produktdetails. Jede Bewegung ist eine Bestandsbuchung: ein Zugang mit positiver Menge, ein Abgang mit negativer Menge. Der Bestand eines Lagers ist die Summe aller Buchungen dieses Produkts in diesem Lager.

Lager und Lagerplätze richten Sie vorher unter [Einstellungen > Produkte > Lager](../14-einstellungen/41-lager.md) und [Einstellungen > Produkte > Lagerplätze](../14-einstellungen/59-lagerplaetze.md) ein.

## Bestand eines Produkts ansehen

1. Öffnen Sie unter **Produkte > Produkte** das gewünschte Produkt.
2. Wechseln Sie in den Reiter **Lagerbestand**.

   ![Reiter Lagerbestand mit der Lagerliste links und den Bestandsbuchungen rechts, markiert die Schaltflächen Neue Bestandsbuchung und Bestand umlagern](../screenshots/275-produkt-lagerbestand.jpg)

Links steht jedes Lager mit dem aktuellen **Lagerbestand** des Produkts. Rechts stehen die einzelnen Buchungen mit diesen Spalten:

- **Lager** und **Lagerplatz**, auf die gebucht wurde
- **Charge**, wenn das Produkt chargenpflichtig ist
- **Buchung**: Zugänge grün, Abgänge rot
- **Beschreibung**: der Text, den Sie beim Buchen eingeben, bei Buchungen aus Aufträgen die Auftragsnummer
- **Lagerbestand**: der Bestand im jeweiligen Lager nach dieser Buchung
- **Erstellt am** und **Erstellt von**

Klicken Sie links auf ein Lager, zeigt die rechte Tabelle nur noch die Buchungen dieses Lagers. Den Filter entfernen Sie über das Kreuz an der Filtermarke über der Tabelle.

![Lager Hauptlager Überlingen ausgewählt, die Buchungsliste ist auf dieses Lager gefiltert](../screenshots/276-lagerbestand-gefiltert.jpg)

> **Hinweis:** Die Buchungstabelle ist breiter als die Seite. Liegen die Schaltflächen **Neue Bestandsbuchung** und **Bestand umlagern** bei Ihnen außerhalb des sichtbaren Bereichs, scrollen Sie die Seite nach rechts.

Buchungen, die aus einem Auftrag stammen, haben in der Spalte **Aktionen** die Schaltfläche **Auftrag anzeigen**. Sie öffnet den zugehörigen Auftrag.

## Bestand buchen

So buchen Sie einen Zugang, zum Beispiel einen Wareneingang ohne Bestellung, oder einen Abgang:

1. Klicken Sie im Reiter **Lagerbestand** auf **Neue Bestandsbuchung**.
2. Wählen Sie das **Lager**. Vorbelegt ist das Lager, das Sie links ausgewählt haben, sonst das Standardlager.
3. Wählen Sie den **Lagerplatz**. Angeboten werden nur aktive Lagerplätze dieses Lagers, die als Lagerplatz markiert sind. Verlangt das Lager einen Lagerplatz, ist das Feld für Zugänge Pflicht.
4. Bei chargenpflichtigen Produkten wählen Sie die **Charge**. Für Zugänge ist sie Pflicht. Gesperrte Chargen stehen nicht zur Auswahl.
5. Tragen Sie unter **Buchung** die Menge ein: positiv für einen Zugang, negativ für einen Abgang.
6. Tragen Sie optional den **Einkaufspreis** je Einheit und eine **Beschreibung** ein.
7. Klicken Sie auf **Speichern**.

![Dialog Neue Bestandsbuchung mit Lager, Lagerplatz WE, Buchung 1200, Einkaufspreis und Beschreibung](../screenshots/277-neue-bestandsbuchung.jpg)

Bei Produkten mit Seriennummern zeigt der Dialog zusätzlich **Seriennummernbereich**, **Seriennummer**, **Hersteller-Seriennummer** und den Schalter **Hersteller-Seriennummer verwenden**. Ist der Schalter an, übernimmt Nuxbe die Hersteller-Seriennummer als Seriennummer. Siehe [Seriennummern](2-seriennummern.md).

> **Hinweis:** Bei Variantenprodukten bucht Nuxbe nur auf die einzelnen Varianten, nicht auf das übergeordnete Produkt.

## Bestand umlagern

Mit **Bestand umlagern** verschieben Sie Ware von einem Lagerplatz auf einen anderen, im selben Lager oder in ein anderes Lager. Nuxbe bucht dabei einen Abgang am Quellplatz und einen Zugang am Ziel, beide mit dem Einkaufspreis und der Charge der ursprünglichen Buchung.

1. Klicken Sie im Reiter **Lagerbestand** auf **Bestand umlagern**.
2. Wählen Sie das **Lager**, aus dem die Ware kommt, und den **Quell-Lagerplatz**.
3. Wählen Sie das **Ziellager** und den **Ziel-Lagerplatz**. Als Ziel kommen nur aktive Plätze in Frage, die als Lagerplatz markiert sind.
4. Wählen Sie bei chargenpflichtigen Produkten die **Charge**.
5. Tragen Sie die Menge im Feld **Betrag** ein und optional eine **Beschreibung**.
6. Klicken Sie auf **Speichern**.

![Dialog Bestand umlagern von A-01-02 nach A-01-01 im Hauptlager Überlingen, 500 Stück](../screenshots/278-bestand-umlagern.jpg)

Liegt am Quellplatz weniger frei verfügbarer Bestand als die gewünschte Menge, bricht Nuxbe ab und meldet, dass der Quell-Lagerplatz nicht genug Bestand hat. Ware auf Lagerplätzen der Art **Transit** und auf inaktiven Plätzen zählt dabei nicht mit.

> **Hinweis:** Das Mengenfeld heißt im Dialog **Betrag**. Gemeint ist die Stückzahl, nicht ein Geldbetrag.

## Aus welchem Bestand Nuxbe entnimmt

Bucht Nuxbe Ware für einen Auftrag aus oder lagert sie um, wählt es die Zugänge, aus denen entnommen wird, nach der **Entnahmestrategie**:

- **FIFO**: die ältesten Zugänge zuerst
- **LIFO**: die jüngsten Zugänge zuerst
- **FEFO**: die Charge mit dem frühesten Ablaufdatum zuerst; Zugänge ohne Ablaufdatum kommen zuletzt

Die Strategie stellen Sie am Produkt im Reiter **Allgemein** ein. Ist dort nichts gewählt, gilt die Strategie des Lagers, ohne Angabe FIFO. Gesperrte Chargen, inaktive Lagerplätze und Transitplätze lässt Nuxbe bei der Entnahme aus.

## Lagerfelder am Produkt

Im Reiter **Allgemein** der Produktdetails steuern diese Felder im Bereich **Attribute** das Lagerverhalten:

![Bereich Attribute eines Produkts, markiert Chargenpflichtig und Entnahmestrategie](../screenshots/274-produkt-lagerattribute.jpg)

- **Ist NOS**: Das Produkt darf ins Minus gebucht werden. Fehlt Bestand, bucht Nuxbe den Rest trotzdem aus, statt mit einer Meldung abzubrechen.
- **Chargenpflichtig**: Jeder Zugang braucht eine Charge. Der Reiter **Chargen** erscheint. Siehe [Chargen und ablaufender Bestand](5-chargen.md).
- **Entnahmestrategie**: FIFO, LIFO oder FEFO für dieses Produkt, siehe oben.
- **Mindestrestlaufzeit (Tage)**: wird am Produkt gespeichert. Nuxbe selbst wertet das Feld beim Buchen nicht aus.

Ob ein Produkt Seriennummern führt, lässt sich in der Oberfläche nicht umschalten. Das Merkmal wird beim Anlegen über Import oder Schnittstelle gesetzt.

## Bestand aus Aufträgen

Ob Lieferscheine, Rechnungen oder Bestellungen den Bestand automatisch ändern, legen Sie je Auftragsart fest. Das beschreibt [Drucklayouts und Lagerbuchungen](../4-auftraege/7-drucklayouts.md).

## Weiterführende Themen

- [Chargen und ablaufender Bestand](5-chargen.md)
- [Seriennummern](2-seriennummern.md)
- [Lager](../14-einstellungen/41-lager.md)
- [Lagerplätze](../14-einstellungen/59-lagerplaetze.md)
