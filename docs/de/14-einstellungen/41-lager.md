# Lager

Unter **Einstellungen > Produkte > Lager** legen Sie die Lager an, in denen Nuxbe Bestand führt. Ein Lager kann ein eigener Standort sein oder ein Bereich am selben Standort, zum Beispiel ein Außenlager.

## Übersicht

1. Navigieren Sie zu **Einstellungen > Produkte > Lager**.

   ![Liste der Lager mit Hauptlager Überlingen und Außenlager Markdorf, markiert die Schaltfläche Neu](../screenshots/270-einstellungen-lager.jpg)

2. Die Tabelle zeigt den **Namen** jedes Lagers. Über die Spalteneinstellungen blenden Sie weitere Spalten ein.

## Lager anlegen oder bearbeiten

1. Klicken Sie auf **Neu** oder in der Zeile eines Lagers auf **Bearbeiten**.
2. Füllen Sie den Dialog **Lager** aus:
   - **Name**: die Bezeichnung des Lagers, zum Beispiel "Hauptlager Überlingen"
   - **Ist Standard**: Das Standardlager nimmt Nuxbe, wenn eine Buchung oder Auftragsposition kein Lager angibt. Es kann nur ein Standardlager geben; setzen Sie den Schalter bei einem anderen Lager, verliert das bisherige die Markierung.
   - **Lagerplatz erforderlich**: Jeder Zugang in dieses Lager braucht einen Lagerplatz. Die Plätze legen Sie unter [Lagerplätze](59-lagerplaetze.md) an.
   - **Entnahmestrategie**: FIFO, FEFO oder LIFO. Sie gilt für alle Produkte, die am Produkt selbst keine eigene Strategie haben.
3. Klicken Sie auf **Speichern**.

![Dialog Lager mit Name Hauptlager Überlingen, Ist Standard und Lagerplatz erforderlich eingeschaltet, Entnahmestrategie FIFO](../screenshots/271-lager-bearbeiten.jpg)

Bei **FIFO** entnimmt Nuxbe zuerst aus den ältesten Zugängen, bei **LIFO** aus den jüngsten. **FEFO** nimmt zuerst die Charge, die am frühesten abläuft. Mehr dazu unter [Lagerbestand](../6-produkte/4-lagerbestand.md).

## Lager löschen

Klicken Sie in der Zeile des Lagers auf **Löschen** und bestätigen Sie die Abfrage.

> **Hinweis:** Ein Lager, auf das schon Bestand gebucht wurde, lässt sich nicht löschen. Nuxbe meldet dann, dass das Lager Bestandsbuchungen hat.

## Weiterführende Themen

- [Lagerplätze](59-lagerplaetze.md)
- [Lagerbestand](../6-produkte/4-lagerbestand.md)
- [Drucklayouts und Lagerbuchungen](../4-auftraege/7-drucklayouts.md)
- [Einstellungen](0-index.md)
