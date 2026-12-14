# Drucklayouts und Lagerbuchungen

Ein Drucklayout ist eine Belegvorlage, aus der Nuxbe ein PDF erzeugt: Rechnung, Lieferschein, Auftragsbestätigung und so weiter. Welche Layouts ein Auftrag anbietet, legt seine Auftragsart fest. Dort stellen Sie auch ein, bei welchen Belegen Nuxbe Bestand reserviert oder ausbucht.

## Verfügbare Drucklayouts

Für Aufträge bringt Nuxbe diese Layouts mit:

| Layout | Verwendung |
|---|---|
| **Angebot** | Angebot an den Kunden |
| **Auftragsbestätigung** | Bestätigung eines Auftrags |
| **Lieferschein** | Begleitpapier zur Lieferung |
| **Proformarechnung** | Rechnung zur Vorabinformation, ohne Rechnungsnummer |
| **Rechnung** | Rechnung mit Rechnungsnummer |
| **Schlussrechnung** | Abschlussrechnung eines Auftrags mit Teilaufträgen |
| **Gutschrift** | Gutschrift zu einer Rechnung |
| **Retoure** | Beleg zur Rücksendung |
| **Kündigungsbestätigung** | nur bei Abonnements |
| **Lieferantenbestellung** | nur bei Einkaufsarten, als einziges Layout |

Installierte Erweiterungen können weitere Layouts hinzufügen.

Nuxbe blendet Layouts aus, die zum Auftrag gerade nicht passen:

- Hat ein Auftrag Teilaufträge, fällt die **Rechnung** weg. Die **Schlussrechnung** erscheint erst, wenn alle Teilaufträge eine Rechnungsnummer haben. Gutschriften und Retouren zählen dabei nicht als Teilaufträge.
- Die **Schlussrechnung** gibt es nur bei Auftragsarten vom Typ Auftrag.
- Ein Teilauftrag eines Sammelauftrags bietet weder Rechnung noch Schlussrechnung an.

## Drucklayouts einer Auftragsart festlegen

1. Navigieren Sie zu **Einstellungen > Aufträge > Auftragsarten**.
2. Klicken Sie bei der Auftragsart auf **Bearbeiten**.
3. Wählen Sie unter **Druckvorlagen** alle Layouts, die Aufträge dieser Art anbieten sollen.
4. Wählen Sie unter **Bestand buchen** die Layouts, bei deren Erstellung Nuxbe den Bestand ausbuchen soll, typischerweise den **Lieferschein**.
5. Wählen Sie unter **Bestand reservieren** die Layouts, bei deren Erstellung Nuxbe den Bestand nur reservieren soll, zum Beispiel die **Auftragsbestätigung**.
6. Klicken Sie auf **Speichern**.

![Auftragsart Auftrag mit Druckvorlagen Rechnung, Proformarechnung, Auftragsbestätigung und Lieferschein, Bestand buchen beim Lieferschein und Bestand reservieren bei der Auftragsbestätigung](../screenshots/283-auftragsart-drucklayouts.jpg)

Steht ein Layout in beiden Feldern, bucht Nuxbe aus. Ist unter **Druckvorlagen** nichts gewählt, bietet die Auftragsart keine Belege an.

Die Texte oberhalb und unterhalb der Positionen pflegen Sie in derselben Maske in **Dokument Kopfzeile** und **Dokument Fußzeile**, siehe [Auftragsarten](../14-einstellungen/11-auftragsarten.md).

## Beleg ansehen und erzeugen

Im Auftrag gibt es dafür zwei Schaltflächen:

- **Vorschau** öffnet eine Liste der Layouts. Ein Klick zeigt den Beleg in einem Fenster an, mit **Herunterladen** als PDF. Eine Vorschau ändert nichts am Auftrag und bucht keinen Bestand.
- **Dokumente erstellen** öffnet einen Dialog mit einer Zeile je Layout und den Spalten **E-Mail**, **Herunterladen**, **Vorschau** und **Erstellen erzwingen**. Haben Sie Drucker eingerichtet, kommt die Spalte **Drucken** dazu. Mit **Fortsetzen** erzeugt Nuxbe die gewählten Belege. Die Einzelheiten stehen unter [Auftragsdetails](2-auftrag-detail.md).

![Vorschau des Lieferscheins zu Auftrag 1 mit drei Positionen](../screenshots/289-druckvorschau-lieferschein.jpg)

**Rechnung**, **Schlussrechnung** und **Gutschrift** vergeben beim ersten Erzeugen die Rechnungsnummer und das Rechnungsdatum und sperren den Auftrag. Ein Auftrag im Status Entwurf wechselt dabei auf offen. Steht das Layout bei der Auftragsart unter **Bestand buchen** oder **Bestand reservieren**, bucht oder reserviert Nuxbe außerdem den Bestand, wie im nächsten Abschnitt beschrieben.

Wie ein Layout aussieht (Logo, Anschrift, Schrift, Fußzeile), gestalten Sie mit der Erweiterung **Drucklayout Editor** unter **Einstellungen > System > Drucklayouts**, sofern sie installiert ist. Sie hat eine eigene Anleitung in der Wissensdatenbank.

## Bestand über Belege buchen

Erzeugen Sie einen Beleg, der bei der Auftragsart unter **Bestand buchen** oder **Bestand reservieren** steht, behandelt Nuxbe jede Position mit Produkt so:

1. Nuxbe nimmt die offene Menge der Position: bestellte Menge abzüglich dessen, was für diese Position schon gebucht ist. Ein zweiter Lieferschein zum selben Auftrag bucht also nichts doppelt.
2. Gebucht wird im Lager der Position. Hat die Position kein Lager, nimmt Nuxbe das Standardlager.
3. Bei **Bestand reservieren** hält Nuxbe die Menge für diesen Auftrag zurück. Reservierter Bestand steht anderen Aufträgen und Umlagerungen nicht mehr zur Verfügung, bleibt aber im Lagerbestand.
4. Bei **Bestand buchen** bucht Nuxbe zuerst die reservierte Menge aus, dann den Rest nach der Entnahmestrategie des Produkts (FIFO, LIFO oder FEFO), mit Lagerplatz und Charge der jeweiligen Zugänge.

Reicht der freie Bestand nicht, bricht Nuxbe ab und erzeugt den Beleg nicht. Die Meldung nennt Lager und Produkt. Ausnahme sind Produkte mit **Ist NOS**: Hier bucht Nuxbe den fehlenden Rest trotzdem aus, der Bestand wird negativ.

> **Hinweis:** Nuxbe bucht jede Position mit Produkt, auch Dienstleistungen. Setzen Sie bei Dienstleistungen und anderen Produkten ohne Lagerbestand **Ist NOS**, sonst bricht das Erzeugen des Belegs mit der Meldung über fehlenden Bestand ab.

Die Buchungen sehen Sie im Produkt im Reiter **Lagerbestand**. Sie tragen die Auftragsnummer in der Beschreibung, und **Auftrag anzeigen** führt zum Auftrag zurück.

![Bestandsbuchungen des Montageklebers aus Auftrag 1, zwei Abgänge aus zwei Chargen mit der Schaltfläche Auftrag anzeigen](../screenshots/286-lagerbuchung-aus-auftrag.jpg)

### Welche Auftragsarten Bestand bewegen

| Auftragsart | Wirkung |
|---|---|
| Auftrag, Angebot, Teilauftrag, Sammelauftrag, Pos | Abgang oder Reservierung |
| Bestellung (Einkauf), Retoure | Zugang, nur über **Bestand buchen**; **Bestand reservieren** hat keine Wirkung |
| Gutschrift, Abonnement, Einkaufsabonnement, Einkaufsgutschrift | keine Lagerbuchung |

> **Hinweis:** Ein Zugang aus einer Bestellung oder Retoure wird ohne Lagerplatz und ohne Charge gebucht. Bei einem Lager mit **Lagerplatz erforderlich** und bei chargenpflichtigen Produkten lehnt Nuxbe diesen Zugang ab. Buchen Sie solche Zugänge im Produkt über **Neue Bestandsbuchung**.

## Lager einer Position wählen

Gibt es mehr als ein Lager, zeigt der Positionsdialog nach der Auswahl eines Produkts das Feld **Lager**. Den Dialog öffnen Sie im Auftrag mit **Detailiert hinzufügen** oder über eine bestehende Position.

![Positionsdialog für Akku-Bohrschrauber BS 18 mit dem Feld Lager](../screenshots/284-auftragsposition-lager.jpg)

Mit nur einem Lager entfällt das Feld, und Nuxbe bucht immer dort.

## Beispiel: reservieren mit der Auftragsbestätigung

Bei der Auftragsart **Auftrag** steht die Auftragsbestätigung unter **Bestand reservieren** und der Lieferschein unter **Bestand buchen**.

1. Öffnen Sie den Auftrag und klicken Sie auf **Dokumente erstellen**.
2. Setzen Sie in der Zeile **Auftragsbestätigung** den Haken bei **Herunterladen** und klicken Sie auf **Fortsetzen**.

   ![Dialog Dokumente erstellen, Haken bei Herunterladen in der Zeile Auftragsbestätigung](../screenshots/285-dokumente-erstellen-lager.jpg)

3. Nuxbe reserviert die Mengen aller Positionen. Ist die Ware versandfertig, erzeugen Sie auf dieselbe Weise den **Lieferschein**. Erst dann bucht Nuxbe den Bestand aus.

## Weiterführende Themen

- [Auftragsdetails](2-auftrag-detail.md)
- [Auftragsarten](../14-einstellungen/11-auftragsarten.md)
- [Lagerbestand](../6-produkte/4-lagerbestand.md)
- [Drucker](../14-einstellungen/56-drucker.md)
