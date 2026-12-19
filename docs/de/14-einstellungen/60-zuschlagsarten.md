# Zuschlagsarten

Unter **Einstellungen > Personalwesen > Zuschlagsarten** legen Sie fest, für welche Arbeitszeiten ein Zuschlag anfällt: Nachtarbeit, Sonntagsarbeit, Feiertagsarbeit und Arbeit an bestimmten Tagen wie Heiligabend oder dem 1. Mai. nuxbe berechnet die Zuschläge danach für jede erfasste Arbeitszeit selbst.

## Übersicht

Die Tabelle zeigt alle Zuschlagsarten mit Name, Lohnart, Zuschlagsart, Prozentsatz, Uhrzeit von und bis, Steuerfrei und Ist Aktiv.

## Zuschlagsart anlegen

1. Klicken Sie auf **Neu**.
2. Füllen Sie die Felder aus:
   - **Name**: Bezeichnung, wie sie in der Auswertung erscheint, zum Beispiel "Nachtzuschlag 25 %".
   - **Zuschlagsart**: Nacht, Sonntag, Feiertag oder Datum.
   - **Prozentsatz**: Höhe des Zuschlags, zum Beispiel 25 für 25 %.
   - **Monat** und **Tag**: nur bei der Zuschlagsart Datum, zum Beispiel 12 und 24 für Heiligabend.
   - **Von** und **Bis**: das Zeitfenster, in dem der Zuschlag gilt. Bei Nacht ist es Pflicht, bei den anderen Arten optional. Füllen Sie beide Felder oder keines. Bleiben beide leer, gilt der Zuschlag den ganzen Tag. Ein Fenster wie 20:00 bis 06:00 geht über Mitternacht.
   - **Lohnart**: optional, die Lohnart Ihrer Lohnabrechnung. Sie erscheint in der Auswertung neben den Stunden.
   - **Steuerfrei (Sonntag, Feiertag, Nacht)**: markiert den Zuschlag als steuerfreien SFN Zuschlag.
   - **Ist Aktiv**: nur aktive Zuschlagsarten werden berechnet.
3. Klicken Sie auf **Speichern**.

## So rechnet nuxbe

- Berechnet werden abgeschlossene Tagesarbeitszeiten eines Mitarbeiters. Pausen innerhalb der Arbeitszeit und eine an der Arbeitszeit eingetragene Pausendauer bekommen keinen Zuschlag. Eine Pause, die das Arbeitszeitmodell automatisch abzieht, verringert die Zuschläge nicht.
- Eine Arbeitszeit über Mitternacht zählt mit allen Zuschlägen zu dem Tag, an dem sie begonnen hat, so wie ihre Stunden am Mitarbeitertag. Welche Minuten einen Zuschlag bekommen, richtet sich trotzdem nach der Uhrzeit: von Sonntag 23:00 bis Montag 01:00 gibt es eine Stunde Sonntagszuschlag.
- Feiertage kommen aus den [Feiertagen](32-feiertage.md). Es zählen ganztägige Feiertage, die für alle Standorte oder für den Standort des Mitarbeiters gelten.
- Nachtzuschläge kommen zu den Tageszuschlägen hinzu. Wer am Sonntag um 22 Uhr arbeitet, bekommt Sonntags und Nachtzuschlag.
- Innerhalb der Nachtzuschläge gilt für jede Minute nur der höchste Satz, ebenso innerhalb der Tageszuschläge (Sonntag, Feiertag, Datum). Ein Feiertag mit 125 % ersetzt also den Sonntagszuschlag mit 50 %, und der 25. Dezember mit 150 % ersetzt den Feiertagszuschlag.
- Ändern Sie eine Arbeitszeit, rechnet nuxbe deren Zuschläge neu. Bereits berechnete Zuschläge behalten den Prozentsatz und das Kennzeichen Steuerfrei, die zum Zeitpunkt der Berechnung galten.

## Beispiel

| Name | Zuschlagsart | Prozentsatz | Von | Bis | Monat/Tag |
|---|---|---|---|---|---|
| Nachtzuschlag | Nacht | 25 | 20:00 | 06:00 | |
| Nachtzuschlag 0 bis 4 Uhr | Nacht | 40 | 00:00 | 04:00 | |
| Sonntagszuschlag | Sonntag | 50 | | | |
| Feiertagszuschlag | Feiertag | 125 | | | |
| Heiligabend ab 14 Uhr | Datum | 150 | 14:00 | 00:00 | 12/24 |
| Silvester ab 14 Uhr | Datum | 125 | 14:00 | 00:00 | 12/31 |
| 1. Weihnachtstag | Datum | 150 | | | 12/25 |
| 2. Weihnachtstag | Datum | 150 | | | 12/26 |
| 1. Mai | Datum | 150 | | | 5/1 |

> **Hinweis:** Welche Sätze steuerfrei sind, regelt das Steuerrecht. Stimmen Sie Prozentsätze und Lohnarten mit Ihrer Lohnabrechnung ab.

## Weiterführende Themen

- [Zuschläge](../7-personalwesen/10-zuschlaege.md): Auswertung der Zuschläge je Monat
- [Feiertage](32-feiertage.md): Feiertage und Standorte pflegen
- [Arbeitszeittypen](36-arbeitszeittypen.md): Arbeitszeittypen verwalten
