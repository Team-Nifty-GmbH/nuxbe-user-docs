# Gehalt und Personalkosten

Im Tab **Gehalt** eines Mitarbeiters hinterlegen Sie Grundgehalt, Stundensatz, Arbeitgeberanteil und weitere Gehaltsbestandteile. Nuxbe berechnet daraus die monatlichen Personalkosten zum heutigen Tag. Das ist eine Kostenübersicht für die Unternehmensführung und ersetzt keine Lohnabrechnung.

## Tab Gehalt öffnen

1. Navigieren Sie zu **Personalwesen > Mitarbeiter** und öffnen Sie den gewünschten Mitarbeiter.
2. Klicken Sie auf den Tab **Gehalt**.

   ![Tab Gehalt mit Grundgehalt, Arbeitgeberanteil, monatlichen Personalkosten und drei Gehaltsbestandteilen](../screenshots/250-gehalt-tab.jpg)

> **Hinweis:** Der Tab hat eine eigene Berechtigung. Wer Mitarbeiter sehen darf, sieht deshalb noch kein Gehalt. Grundgehalt, Stundensatz, Arbeitgeberanteil und Gehaltsbestandteile erscheinen auch nicht in der Mitarbeiterliste, in der Suche, in Exporten oder in der API.

## Gehalt erfassen

Die Karte **Gehalt** enthält drei Felder:

- **Grundgehalt**: gilt für die Gehaltsarten Monatlich und Jährlich. Bei Jährlich rechnet Nuxbe mit einem Zwölftel.
- **Stundensatz**: gilt für die Gehaltsart Stündlich. Nuxbe rechnet Stundensatz mal Wochenstunden des aktuellen Arbeitszeitmodells mal 52, geteilt durch 12.
- **Arbeitgeberanteil in %**: der Arbeitgeberanteil zur Sozialversicherung in Prozent vom Bruttogehalt.

Die Gehaltsart selbst wählen Sie im Tab **Allgemein**. Klicken Sie nach einer Änderung auf **Speichern**.

## Monatliche Personalkosten

Die Karte **Monatliche Personalkosten** zeigt drei Werte:

- **Bruttogehalt**: Grundgehalt beziehungsweise Stundenlohn pro Monat plus der Monatsanteil aller heute gültigen Gehaltsbestandteile.
- **Arbeitgeberanteile**: Bruttogehalt mal Arbeitgeberanteil in Prozent.
- **Gesamt**: Summe aus beiden.

Die Lohnsteuer kommt nicht dazu, sie ist bereits Teil des Bruttogehalts. Der Arbeitgeberanteil gilt für das gesamte Brutto einschließlich aller Bestandteile. Sozialversicherungsfreie Bestandteile bildet Nuxbe nicht gesondert ab.

## Gehaltsbestandteile anlegen

Gehaltsbestandteile sind regelmäßige Zahlungen zusätzlich zum Grundgehalt, zum Beispiel ein Fahrtkostenzuschuss oder Weihnachtsgeld.

1. Klicken Sie unter der Karte auf **Neu**.
2. Füllen Sie das Fenster **Gehaltsbestandteil** aus:
   - **Name**: Bezeichnung des Bestandteils
   - **Betrag**: Betrag je Zahlung. Negative Beträge sind erlaubt, etwa für eine Gehaltsumwandlung.
   - **Zahlungsintervall**: Wöchentlich, Zweiwöchentlich, Monatlich, Vierteljährlich oder Jährlich
   - **Gültig ab** und **Gültig bis**: optionaler Zeitraum. Ohne Angabe gilt der Bestandteil unbegrenzt.
3. Klicken Sie auf **Speichern**.

Nuxbe rechnet jeden Bestandteil auf einen Monat um (Betrag mal Zahlungen pro Jahr, geteilt durch 12). Ein jährliches Weihnachtsgeld von 1.200,00 € zählt also mit 100,00 € im Monat. Über **Bearbeiten** und **Löschen** in der Tabelle ändern oder entfernen Sie einen Bestandteil.

## Widgets auf dem Personalwesen Dashboard

Für das [Dashboard](2-dashboard.md) unter **Personalwesen > Dashboard** gibt es drei Widgets zu den Personalkosten:

- **Personalkosten**: Summe der monatlichen Personalkosten, darunter Brutto und Arbeitgeberanteile pro Monat
- **Personalkosten pro Abteilung**: Balkendiagramm der Kosten je Abteilung, Mitarbeiter ohne Abteilung erscheinen unter **Ohne Abteilung**
- **Personalkosten pro Mitarbeiter**: Tabelle mit Name, Abteilung, Bruttogehalt, Arbeitgeberanteilen und Gesamt

![Personalwesen Dashboard mit den Widgets zu Personalkosten und Personalakten](../screenshots/260-personalwesen-dashboard-personalkosten.jpg)

Gezählt werden nur beschäftigte Mitarbeiter: aktiv, mit Arbeitszeitmodell und mit einem Eintrittsdatum und Austrittsdatum, die den heutigen Tag einschließen. Das ist dieselbe Auswahl wie bei den Widgets zur Mitarbeiterzahl.

Die Widgets sind nicht von Anfang an auf dem Dashboard. Klicken Sie auf das Stiftsymbol oben rechts, um das Dashboard zu bearbeiten und die Widgets hinzuzufügen. Jedes Widget hat eine eigene Berechtigung.

## Weiterführende Themen

- [Mitarbeiterdetails](7-mitarbeiter-detail.md): Übersicht aller Tabs eines Mitarbeiters
- [Dashboard](2-dashboard.md): Personalwesen Dashboard
- [Arbeitszeitmodelle](../14-einstellungen/35-arbeitszeitmodelle.md): Wochenstunden für Stundenlöhne
