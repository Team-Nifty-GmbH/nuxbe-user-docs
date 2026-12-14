# Chargen und ablaufender Bestand

Für Ware mit Haltbarkeit oder Herstellerchargen führen Sie den Bestand je Charge. Jeder Zugang eines chargenpflichtigen Produkts gehört zu genau einer Charge, und Nuxbe kennt dadurch für jeden Bestand das Ablaufdatum.

## Produkt chargenpflichtig machen

1. Öffnen Sie das Produkt und klicken Sie auf **Bearbeiten**.
2. Setzen Sie im Bereich **Attribute** den Haken **Chargenpflichtig**.
3. Wählen Sie bei Ware mit Ablaufdatum als **Entnahmestrategie** am besten **FEFO**. Dann entnimmt Nuxbe immer zuerst die Charge, die am frühesten abläuft.
4. Klicken Sie auf **Speichern**.

Danach erscheint in den Produktdetails der Reiter **Chargen**.

## Chargen anlegen

1. Wechseln Sie in den Reiter **Chargen** und klicken Sie auf **Neu**.

   ![Reiter Chargen des Produkts Montagekleber MK 300 mit drei Chargen](../screenshots/279-produkt-chargen.jpg)

2. Füllen Sie den Dialog **Charge** aus:
   - **Chargennummer** (Pflicht)
   - **Chargennummer des Lieferanten**
   - **Ursprungsland**
   - **Hergestellt am** und **Läuft ab am**
   - **Gesperrt am**: Datum und Uhrzeit einer Sperre
   - **Beschreibung**
3. Klicken Sie auf **Speichern**.

![Dialog Charge mit Chargennummer MK-2702-B, Lieferantencharge und Ablaufdatum](../screenshots/280-charge-bearbeiten.jpg)

Über **Bearbeiten** und **Löschen** in der Zeile ändern oder entfernen Sie eine Charge.

## Bestand mit Charge buchen

Bei **Neue Bestandsbuchung** und **Bestand umlagern** erscheint für chargenpflichtige Produkte das Feld **Charge**. Ein Zugang ohne Charge wird abgelehnt. Der Ablauf steht unter [Lagerbestand](4-lagerbestand.md).

## Charge sperren

Sobald in einer Charge unter **Gesperrt am** ein Datum steht, nimmt Nuxbe sie aus dem Verkehr, auch wenn das Datum in der Zukunft liegt:

- Bei neuen Buchungen und Umlagerungen steht sie nicht mehr zur Auswahl.
- Aufträge reservieren oder entnehmen keinen Bestand mehr aus dieser Charge.

Der Bestand selbst bleibt gebucht und ist im Reiter **Lagerbestand** weiter sichtbar.

## Ablaufenden Bestand prüfen

Unter **Produkte > Ablaufender Bestand** sehen Sie über alle Produkte hinweg, welcher noch vorhandene Bestand bald abläuft.

![Liste Ablaufender Bestand mit Zeitraum Tage und 90 Tagen, eine Charge Montagekleber MK 300 im Hauptlager](../screenshots/281-ablaufender-bestand.jpg)

1. Wählen Sie den **Zeitraum**: **Heute**, **Diese Woche**, **Dieser Monat**, **Dieses Quartal**, **Dieses Jahr** oder **Tage**.
2. Bei **Tage** wählen Sie im Feld daneben 7, 30, 90, 180 oder 365 Tage ab heute.

Die Liste zeigt Produkt, Charge, Ablaufdatum der Charge, Lager, Lagerplatz und den **Verbleibenden Bestand** aus dem jeweiligen Zugang. Bestand, dessen Charge schon abgelaufen ist, bleibt bewusst in der Liste, bis er ausgebucht ist. Zugänge, die vollständig verkauft oder umgelagert sind, erscheinen nicht.

## Weiterführende Themen

- [Lagerbestand](4-lagerbestand.md)
- [Produktdetails](3-produkt-detail.md)
