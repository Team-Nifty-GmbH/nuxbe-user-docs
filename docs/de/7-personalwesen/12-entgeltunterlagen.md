# Entgeltunterlagen

Ab dem 01.01.2027 müssen Arbeitgeber ihre Entgeltunterlagen nach § 8 der Beitragsverfahrensverordnung (BVV) elektronisch führen, dem Mitarbeiter zugeordnet und unveränderbar. In Nuxbe liegen diese Unterlagen in der [Personalakte](11-personalakte.md). Dieses Kapitel beschreibt, wie Sie die passenden Dokumentarten anlegen, die Unterlagen für eine Betriebsprüfung der Rentenversicherung exportieren und unvollständige Personalakten finden.

## Dokumentarten nach § 8 BVV anlegen

1. Navigieren Sie zu **Einstellungen > Personalwesen > Dokumentarten**.
2. Klicken Sie auf **Dokumentarten nach § 8 BVV anlegen**.

   ![Dokumentarten mit der markierten Schaltfläche Dokumentarten nach § 8 BVV anlegen](../screenshots/258-dokumentarten.jpg)

Nuxbe legt folgende Dokumentarten für Mitarbeiter an, jede als **Entgeltunterlage** mit sechs Jahren Aufbewahrung:

| Dokumentart | Eigener Upload erlaubt | Pflicht |
|---|---|---|
| Arbeitsvertrag | nein | ja |
| Nachweis zur Versicherungsfreiheit | nein | nein |
| Antrag auf Befreiung von der Rentenversicherungspflicht | nein | nein |
| Erklärung zu weiteren Beschäftigungen | ja | nein |
| Arbeitszeitaufzeichnung nach Mindestlohngesetz | nein | nein |
| A1 Bescheinigung | nein | nein |
| Statusfeststellung | nein | nein |
| Bescheid eines Sozialversicherungsträgers | nein | nein |
| Nachweis der Elterneigenschaft | ja | nein |
| Aufenthaltstitel und Arbeitserlaubnis | ja | nein |
| Nachweis Krankenversicherungsschutz | ja | ja |

Die Namen entstehen in der Sprache des Benutzers, der die Schaltfläche klickt. Eine Dokumentart, deren Name schon existiert, legt Nuxbe nicht noch einmal an. Ein zweiter Klick ändert also nichts. Die Einstellungen jeder Art können Sie danach anpassen, siehe [Dokumentarten](../14-einstellungen/58-dokumentarten.md). Eine Entgeltunterlage braucht immer eine Aufbewahrungsfrist, damit genehmigte Dokumente dieser Arten immer gesperrt sind.

## Entgeltunterlagen exportieren

Bei einer Betriebsprüfung der Rentenversicherung geben Sie die Unterlagen gegliedert nach Jahr, Dokumentart und Personalnummer heraus.

1. Navigieren Sie zu **Personalwesen > Mitarbeiter**.
2. Klicken Sie auf **Entgeltunterlagen exportieren**.

   ![Mitarbeiterliste mit der markierten Schaltfläche Entgeltunterlagen exportieren](../screenshots/255-entgeltunterlagen-exportieren-button.jpg)

3. Wählen Sie unter **Dokumentdatum** den Zeitraum, den die Prüfung umfasst.

   ![Fenster Entgeltunterlagen exportieren mit dem Zeitraum für das Dokumentdatum](../screenshots/256-entgeltunterlagen-export-zeitraum.jpg)

4. Klicken Sie auf **Exportieren**.

Sie erhalten die Datei `payroll-records.zip`. Sie enthält jedes genehmigte Dokument einer Entgeltunterlagen Dokumentart, dessen Dokumentdatum im Zeitraum liegt, auch von ausgeschiedenen Mitarbeitern und auch ältere Versionen. Die Ordner sind nach dem Muster `Jahr/Dokumentart/Personalnummer/Datei` aufgebaut. Fehlt die Personalnummer, heißt der Ordner `ID` gefolgt von der internen Mitarbeiter ID.

Dazu kommt die Datei `index.csv` (UTF 8, Semikolon getrennt) mit einer Zeile je Dokument: Personalnummer, Mitarbeiter, Dokumentart, Dokumentdatum, Pfad in der ZIP Datei, SHA 256 Prüfsumme, **Datei unverändert** und **Ersetzt durch** mit der ID der neueren Version.

> **Hinweis:** Für die Prüfsumme liest Nuxbe jede Datei beim Export noch einmal. Bei vielen großen Dateien dauert der Export entsprechend länger.

## Unvollständige Personalakten finden

Das Widget **Status der Personalakten** für das [Dashboard](2-dashboard.md) unter **Personalwesen > Dashboard** erscheint dort mit der Überschrift **Personalakten** und hat zwei Bereiche:

- **Fehlende Pflichtdokumente**: beschäftigte Mitarbeiter, denen ein genehmigtes Dokument einer Pflicht Dokumentart fehlt, mit den fehlenden Arten. Berücksichtigt werden aktive Dokumentarten, die für Mitarbeiter erlaubt sind. Sind alle Akten vollständig, steht dort **Alle Personalakten sind vollständig**.
- **Aufbewahrung abgelaufen**: Mitarbeiter mit Dokumenten, deren Aufbewahrungsfrist vorbei ist, auch ehemalige, mit der Anzahl dieser Dokumente. Diese Dokumente sind nicht mehr gesperrt und können gelöscht werden.

![Dashboard mit dem Widget Personalakten: zwei Mitarbeitern fehlen Pflichtdokumente, bei einer Mitarbeiterin ist die Aufbewahrung eines Dokuments abgelaufen](../screenshots/260-personalwesen-dashboard-personalkosten.jpg)

Jeder Name führt direkt zum Mitarbeiter. Das Widget ist nicht von Anfang an auf dem Dashboard. Fügen Sie es über das Stiftsymbol oben rechts hinzu.

> **Hinweis:** Die Aktionen zum Anlegen der Dokumentarten nach § 8 BVV und zum Export der Entgeltunterlagen haben eigene Berechtigungen. Bei einem Update werden sie keiner bestehenden Rolle zugewiesen.

## Weiterführende Themen

- [Personalakte](11-personalakte.md): Dokumente hochladen, prüfen und versionieren
- [Dokumentarten](../14-einstellungen/58-dokumentarten.md): Pflicht, Entgeltunterlage und Aufbewahrung einstellen
