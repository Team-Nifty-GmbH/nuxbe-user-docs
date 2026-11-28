# Verrechnung im Zahlungslauf

Hat ein Lieferant mehrere offene Rechnungen und eine Gutschrift, zahlen Sie ihm mit einem Zahlungslauf nur den Unterschied. Nuxbe fasst alle Belege eines Empfängers zu einer Position zusammen, zieht offene Gutschriften ab und überweist den Rest in einer einzigen Buchung.

## Was eine Position ist

Eine Position ist eine Überweisung, die die Bank ausführt. Belege gehören zur selben Position, wenn sie denselben Kontakt und dieselbe IBAN haben. Zu jeder Position gehören:

- der Empfänger mit Name und IBAN
- die Belege mit ihren Beträgen, Rechnungen negativ und Gutschriften positiv
- der Betrag, also die Summe der Belege
- der Verwendungszweck

## Gutschriften in den Lauf aufnehmen

1. Navigieren Sie zu **Buchhaltung > Überweisung**.
2. Die Liste zeigt neben offenen Eingangsrechnungen auch offene Lieferantengutschriften. Die Spalte **Auftragsart → Name** zeigt, um welche Art Beleg es sich handelt.
3. Markieren Sie die Rechnungen, die Sie bezahlen möchten. Gutschriften müssen Sie nicht markieren, sie werden automatisch vorgeschlagen.
4. Öffnen Sie das Menü der markierten Zeilen und klicken Sie auf **Zahlungslauf erstellen**.

   ![Überweisungsliste mit markierten Eingangsrechnungen und der Aktion Zahlungslauf erstellen](../screenshots/236-ueberweisungen-zahlungslauf-erstellen.jpg)

In der Liste erscheint eine Gutschrift, wenn sie eine Rechnungsnummer hat, offen ist und ihre Zahlungsart eine manuelle Überweisung verlangt.

## Vorschau: eine Karte je Empfänger

Die [Zahlungslauf-Vorschau](9-zahlungslauf-vorschau.md) zeigt für jeden Empfänger eine Karte. Jede Karte wird eine Überweisung.

![Vorschau mit drei Empfängern, Gutschriften und Verwendungszweck je Karte](../screenshots/237-zahlungslauf-vorschau-positionen.jpg)

### Automatisch vorgeschlagene Gutschriften

Hat ein Lieferant offene Gutschriften, die noch in keinem Zahlungslauf stecken, fügt Nuxbe sie seiner Karte hinzu. Sie tragen die Markierungen **Gutschrift** und **Automatisch vorgeschlagen**. Soll eine Gutschrift nicht verrechnet werden, klicken Sie in ihrer Zeile auf **Entfernen**.

![Vorgeschlagene Gutschrift auf der Karte von Holzbau Brenner GmbH](../screenshots/238-zahlungslauf-vorschau-gutschrift-vorgeschlagen.jpg)

> **Hinweis:** Gutschriften werden nur bei Überweisungen vorgeschlagen, nicht bei Lastschriften.

### Gutschrift höher als die Rechnungen

Eine Gutschrift wird höchstens bis zur Summe der Rechnungen auf derselben Karte verrechnet. Den Rest lässt Nuxbe offen und zeigt unter der Gutschrift zum Beispiel **480,00 € von 600,00 € verrechnet, Rest bleibt offen**. Den offenen Rest können Sie in einem späteren Zahlungslauf verrechnen.

![Gekappte Gutschrift mit Hinweis auf den offenen Rest](../screenshots/239-zahlungslauf-vorschau-gutschrift-gekappt.jpg)

### Beträge anpassen

- Jede Zeile hat ein Betragsfeld. Ein Betrag über dem offenen Betrag des Belegs wird auf den offenen Betrag zurückgesetzt.
- **Saldo-Betrag anwenden** setzt den offenen Betrag des Belegs ein.
- **Skonto-Betrag anwenden** erscheint nur bei Belegen mit Skonto und setzt den Betrag nach Skonto ein.
- Nach jeder Änderung rechnet Nuxbe die Verrechnung der Gutschriften und die Summe der Karte neu.

Ohne Ihr Zutun schlägt die Vorschau den offenen Betrag vor, solange die Skontofrist läuft den Betrag nach Skonto.

### Verwendungszweck

Der Verwendungszweck listet die Belegnummern der Karte, getrennt durch Komma. Er ist höchstens 140 Zeichen lang. Passen nicht alle Nummern hinein, stehen so viele vollständige Nummern darin, wie Platz haben, dahinter die Zahl der fehlenden Belege in Klammern, zum Beispiel **(+4)**, und eine Referenz der Position. Eine Belegnummer wird nie abgeschnitten, damit der Empfänger seine Belege wiederfindet.

## Zahlungslauf anlegen

1. Prüfen Sie alle Karten und die Gesamtsumme unten.
2. Klicken Sie auf **Zahlungslauf erstellen** und bestätigen Sie die Rückfrage.

Nuxbe legt den Zahlungslauf an und öffnet die Liste **Zahlungsläufe**. Zeilen mit dem Betrag 0 werden nicht übernommen. Eine Position, deren Summe in die falsche Richtung zeigt (bei einer Überweisung also eine Gutschrift ohne passende Rechnung), lehnt Nuxbe mit der Meldung **Eine Position darf nicht gegen die Richtung des Zahlungslaufs zeigen.** ab.

## Vollständig verrechnete Positionen

Deckt die Gutschrift die Rechnungen genau ab, ist die Summe der Karte 0,00 €. Hier gibt es nichts zu überweisen. Nuxbe gleicht die Belege stattdessen über ein Verrechnungskonto aus.

Dafür muss Folgendes eingerichtet sein:

- In den [Buchhaltungseinstellungen](../14-einstellungen/22-buchhaltungseinstellungen.md) ist ein **Verrechnungskonto** gewählt. Fehlt es, erscheint **Lege ein Verrechnungskonto fest, bevor eine Gutschrift vollständig verrechnet wird.**
- Bei jedem Kontakt der Position ist ein Aufwandskonto hinterlegt. Fehlt es, erscheint **Hinterlege bei jedem Kontakt einer vollständig verrechneten Position ein Aufwandskonto.**

Beim Anlegen des Zahlungslaufs bucht Nuxbe jeden Beleg der Position zwischen dem Aufwandskonto des Kontakts und dem Verrechnungskonto. Der Buchungstext lautet **Verrechnung im Zahlungslauf** mit der Nummer des Laufs. Danach gelten die Rechnungen als bezahlt. Bei einer gekappten Gutschrift bleibt der Rest offen.

## Positionen im Zahlungslauf

1. Navigieren Sie zu **Buchhaltung > Zahlungsläufe**.
2. Klicken Sie beim Zahlungslauf auf **Bearbeiten**.

Der Dialog zeigt jede Position mit Empfänger, IBAN und Betrag, darunter ihre Belege.

![Dialog Zahlungslauf ausführen mit einer Position und ihren drei Belegen](../screenshots/240-zahlungslauf-ausfuehren-positionen.jpg)

- **Anzeigen** öffnet den Beleg.
- **Löschen** nimmt einen Beleg aus dem Lauf. Nuxbe rechnet die Position neu. Würde sie danach 0,00 € betragen oder in die falsche Richtung zeigen, entfernt Nuxbe die ganze Position mit allen Belegen. Ist keine Position mehr übrig, wird der Zahlungslauf gelöscht.

Eine vollständig verrechnete Position steht mit 0,00 € im Dialog und hat keine Schaltfläche **Löschen**. Sie ist bereits gebucht und lässt sich nicht mehr ändern.

![Vollständig verrechnete Position von Druckerei Albrecht KG mit 0,00 € und ohne Löschen](../screenshots/241-zahlungslauf-verrechnete-position.jpg)

> **Hinweis:** Löschen Sie einen Zahlungslauf, werden nur die Belege der Positionen mit Betrag wieder offen. Belege einer vollständig verrechneten Position bleiben bezahlt.

## Weiterführende Themen

- [Zahlungslauf-Vorschau](9-zahlungslauf-vorschau.md): Karten prüfen und Beträge anpassen
- [Zahlungsläufe](8-zahlungslaeufe.md): Zahlungslauf ausführen
- [Buchhaltungseinstellungen](../14-einstellungen/22-buchhaltungseinstellungen.md): Verrechnungskonto festlegen
- [Buchungskonten](../14-einstellungen/19-buchungskonten.md): Konten anlegen
