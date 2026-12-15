# Zahlungslauf-Vorschau

In der Zahlungslauf-Vorschau prüfen Sie die Zahlungen, bevor Nuxbe den Zahlungslauf anlegt. Die Vorschau fasst die Belege je Empfänger zu einer Karte zusammen. Jede Karte wird eine Zahlung an die Bank.

## Vorschau öffnen

1. Navigieren Sie zu **Buchhaltung > Überweisung** oder **Buchhaltung > Lastschrift**.
2. Markieren Sie die gewünschten Belege.
3. Öffnen Sie das Menü der markierten Zeilen und klicken Sie auf **Zahlungslauf erstellen**.

   ![Zahlungslauf-Vorschau mit einer Karte je Empfänger](../screenshots/237-zahlungslauf-vorschau-positionen.jpg)

## Karten prüfen

Belege mit demselben Kontakt und derselben IBAN landen auf derselben Karte. Jede Karte zeigt:

- oben den Namen und die IBAN des Empfängers
- je Beleg die Belegnummer, **Gesamt Brutto**, **Saldo** und das Betragsfeld
- rechts unten die Summe der Karte
- in der Fußzeile den **Verwendungszweck**

Gutschriften tragen die Markierung **Gutschrift**. Offene Gutschriften desselben Lieferanten fügt Nuxbe bei Überweisungen selbst hinzu und markiert sie mit **Automatisch vorgeschlagen**. Wie die Verrechnung funktioniert, beschreibt [Verrechnung im Zahlungslauf](10-verrechnung-im-zahlungslauf.md).

Unter allen Karten stehen die Anzahl der Überweisungen und die Gesamtsumme.

## Beträge ändern

- Tragen Sie im Betragsfeld einen anderen Betrag ein. Mehr als den offenen Betrag des Belegs übernimmt Nuxbe nicht.
- **Saldo-Betrag anwenden** setzt den offenen Betrag ein.
- **Skonto-Betrag anwenden** setzt den Betrag nach Skonto ein. Die Schaltfläche erscheint nur bei Belegen mit Skonto.
- **Entfernen** nimmt den Beleg aus der Vorschau. Ist eine Karte danach leer, verschwindet sie. Entfernen Sie alle Belege, kehren Sie zur Liste zurück.

## Zahlungslauf erstellen

1. Klicken Sie auf **Zahlungslauf erstellen**.
2. Bestätigen Sie die Rückfrage mit **Ja**.

Nuxbe legt den Zahlungslauf an und öffnet die Liste **Zahlungsläufe**. Bei Lastschriften entsteht je Mandatsart ein eigener Zahlungslauf. **Abbrechen** führt ohne Zahlungslauf zurück zur Liste.

## Validierungswarnungen

Das System prüft vor dem Ausführen, ob alle erforderlichen Daten vorhanden sind. Bei fehlenden oder unvollständigen Daten werden Warnungen angezeigt, beispielsweise:

- **Fehlende IBAN** - Beim Kunden oder Lieferanten ist keine gültige IBAN hinterlegt
- **Fehlendes SEPA-Mandat** - Für eine Lastschrift liegt kein gültiges SEPA-Mandat vor
- **Ungültige Bankverbindung** - Die hinterlegte Bankverbindung ist fehlerhaft oder unvollständig

Beheben Sie diese Warnungen, bevor Sie den Zahlungslauf ausführen, um Rücklastschriften oder abgelehnte Überweisungen zu vermeiden.

## Weiterführende Themen

- [Verrechnung im Zahlungslauf](10-verrechnung-im-zahlungslauf.md): Gutschriften mit Rechnungen verrechnen
- [Zahlungsläufe](8-zahlungslaeufe.md) - Zurück zur Zahlungslauf-Übersicht
- [Lastschriften](6-lastschriften.md) - Einzelne Lastschriften verwalten
- [Überweisungen](7-ueberweisungen.md) - Einzelne Überweisungen verwalten
