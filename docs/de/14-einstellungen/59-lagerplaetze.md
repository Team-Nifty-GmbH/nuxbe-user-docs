# Lagerplätze

Unter **Einstellungen > Produkte > Lagerplätze** gliedern Sie ein Lager in Zonen, Gänge, Regale und Fächer. Bestand lässt sich dann auf einen bestimmten Platz buchen, und die Buchungsliste zeigt, wo die Ware liegt.

## Übersicht

1. Navigieren Sie zu **Einstellungen > Produkte > Lagerplätze**.

   ![Liste der Lagerplätze des Hauptlagers Überlingen als Baum, von Wareneingang über Gang A mit Regalen und Ebenen bis Warenausgang](../screenshots/272-einstellungen-lagerplaetze.jpg)

2. Die Tabelle zeigt die Plätze als Baum: Untergeordnete Plätze stehen eingerückt unter ihrem übergeordneten Platz. Spalten sind **Code**, **Name**, **Lagerplatztyp**, **Lager**, **Übergeordnet**, **Ist Lagerplatz**, **Ist Aktiv** und **Sortiernummer**.

## Lagerplatz anlegen oder bearbeiten

1. Klicken Sie auf **Neu** oder in der Zeile eines Platzes auf **Bearbeiten**.
2. Füllen Sie den Dialog **Lagerplatz** aus:
   - **Lager** (Pflicht)
   - **Code** (Pflicht): die kurze Kennung, zum Beispiel "A-01-02". Innerhalb eines Lagers darf jeder Code nur einmal vorkommen.
   - **Name**: zum Beispiel "Ebene 2"
   - **Lagerplatzart**: Gang, Behälter, Wareneingang, Warenausgang, Packplatz, Sperrlager, Regal, Regalebene, Transit oder Zone
   - **Übergeordnet**: der Platz, zu dem dieser gehört, zum Beispiel das Regal einer Regalebene. Er muss im selben Lager liegen.
   - **Sortiernummer**: bestimmt die Reihenfolge in der Liste
   - **Ist Lagerplatz**: Nur Plätze mit diesem Schalter können Bestand aufnehmen. Gänge und Regale, die nur gliedern, lassen Sie aus.
   - **Aktiv**: Inaktive Plätze stehen bei neuen Buchungen nicht zur Auswahl, und Nuxbe entnimmt keinen Bestand von dort.
3. Klicken Sie auf **Speichern**.

![Dialog Lagerplatz mit Code A-01-02, Name Ebene 2, Art Regalebene und übergeordnetem Regal A-01](../screenshots/273-lagerplatz-bearbeiten.jpg)

## Besondere Lagerplatzarten

Die meisten Arten dienen nur der Übersicht. Wirkung beim Buchen hat nur **Transit**: Ware auf einem Transitplatz ist unterwegs, und Nuxbe zieht sie nicht heran, wenn es Bestand für einen Auftrag reserviert, ausbucht oder umlagert.

Auch ein **Sperrlager** kann Bestand aufnehmen, wenn **Ist Lagerplatz** gesetzt ist. Damit Nuxbe von dort nichts ausliefert, sperren Sie die betroffene Charge oder setzen den Platz auf inaktiv.

## Lagerplatz löschen

Klicken Sie in der Zeile auf **Löschen** und bestätigen Sie die Abfrage. Plätze, auf die schon gebucht wurde oder die untergeordnete Plätze haben, lassen sich nicht löschen.

## Weiterführende Themen

- [Lager](41-lager.md)
- [Lagerbestand](../6-produkte/4-lagerbestand.md)
- [Einstellungen](0-index.md)
