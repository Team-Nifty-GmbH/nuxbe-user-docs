# Auftragsarten

Auftragsarten definieren die verschiedenen Dokumenttypen im System wie Angebot, Auftrag, Rechnung oder Gutschrift. Jede Auftragsart verfügt über eigene Nummernkreise, Druckvorlagen und Verhaltenseinstellungen.

## Übersicht

1. Navigieren Sie zu **Einstellungen > Aufträge > Auftragsarten**.

   ![Auftragsarten verwalten](../screenshots/93-einstellungen-auftragsarten.png)

2. Die Tabelle zeigt alle Auftragsarten mit folgenden Spalten:
   - **Name** - Bezeichnung der Auftragsart
   - **Typ** - Art des Dokuments (Angebot, Auftrag, Rechnung, etc.)
   - **Status** - Ob die Auftragsart aktiv ist
   - **Beschreibung** - Optional eine Erläuterung

## Auftragsart anlegen

1. Klicken Sie auf **Neu**.
2. Füllen Sie das Formular aus:
   - **Name** - Geben Sie eine aussagekräftige Bezeichnung ein (z.B. "Kundenrechnung", "Lieferantengutschrift")
   - **Mandanten** - Wählen Sie einen oder mehrere Mandanten aus, für die diese Auftragsart verfügbar sein soll. Wird kein Mandant zugeordnet, steht die Auftragsart für alle Mandanten zur Verfügung.
   - **Typ** - Wählen Sie den Dokumenttyp (Angebot, Auftrag, Lieferschein, Rechnung, Gutschrift, etc.)
   - **Beschreibung** - Optional eine erklärende Beschreibung
   - **E-Mail-Vorlage** - Wählen Sie eine Vorlage für automatische E-Mails
   - **Kopfzeile** - Optionaler Text für die Dokumentenkopfzeile. Unterstützt [Editor-Variablen](../1-erste-schritte/6-editor-variablen.md).
   - **Fußzeile** - Optionaler Text für die Dokumentenfußzeile. Unterstützt [Editor-Variablen](../1-erste-schritte/6-editor-variablen.md).
   - **Druckvorlagen** - Wählen Sie die Belege, die Aufträge dieser Art anbieten
   - **Bestand buchen** - Belege, bei deren Erstellung Nuxbe den Bestand ausbucht oder einbucht
   - **Bestand reservieren** - Belege, bei deren Erstellung Nuxbe den Bestand nur reserviert. Steht ein Beleg in beiden Feldern, gilt **Bestand buchen**.
   - **Ist aktiv** - Aktivieren Sie die Auftragsart zur Nutzung
   - **Ist versteckt** - Verbergen Sie die Auftragsart in Übersichten
   - **In Sidebar sichtbar** - Zeigen Sie die Auftragsart in der Navigation an
3. Klicken Sie auf **Speichern**.

## Auftragsart bearbeiten

1. Klicken Sie auf eine Auftragsart in der Liste.
2. Passen Sie die gewünschten Einstellungen an.
3. Klicken Sie auf **Speichern**.

## Auftragsart löschen

1. Klicken Sie auf eine Auftragsart in der Liste.
2. Klicken Sie auf **Löschen**.
3. Bestätigen Sie die Sicherheitsabfrage.

> **Hinweis:** Auftragsarten mit zugeordneten Aufträgen können nicht gelöscht werden. Diese werden lediglich als gelöscht markiert und bleiben für historische Daten erhalten.

## Besonderheiten

### Mandantenzuordnung

Eine Auftragsart kann einem oder mehreren Mandanten zugeordnet werden. Wird keine Zuordnung vorgenommen, steht die Auftragsart automatisch für alle Mandanten zur Verfügung.

- Auftragsarten **ohne** Mandantenzuordnung sind global verfügbar und können in Aufträgen jedes Mandanten verwendet werden.
- Auftragsarten **mit** Mandantenzuordnung stehen nur für die zugeordneten Mandanten zur Verfügung.
- Die Mandantenzuordnung kann jederzeit unter **Einstellungen > Aufträge > Auftragsarten** angepasst werden.

### Nummernkreise

Jede Auftragsart kann einen eigenen Nummernkreis verwenden. Dies wird über die zugeordnete Nummernserie gesteuert, die ein Präfix und eine fortlaufende Nummer definiert.

### Folgebelege

Manche Auftragsarten können automatisch Folgebelege erzeugen. Beispielsweise kann aus einem Auftrag automatisch ein Lieferschein oder eine Rechnung generiert werden.

### Lagerbuchungen

Erzeugen Sie einen Beleg, der unter **Bestand buchen** oder **Bestand reservieren** steht, bucht oder reserviert Nuxbe den Bestand aller Positionen. Typisch ist der Lieferschein unter **Bestand buchen** und die Auftragsbestätigung unter **Bestand reservieren**. Eine Vorschau bucht nichts. Die Einzelheiten stehen unter [Drucklayouts und Lagerbuchungen](../4-auftraege/7-drucklayouts.md).

> **Wichtig:** Ändern Sie Auftragsarten-Einstellungen nur mit Bedacht. Änderungen können sich auf bestehende Workflows und Automatisierungen auswirken.

## Weiterführende Themen

- [Einstellungen](0-index.md) - Zurück zur Einstellungsübersicht
- [Editor-Variablen](../1-erste-schritte/6-editor-variablen.md) - Dynamische Variablen in Kopf- und Fußzeilen verwenden
- [Aufträge](../4-auftraege/0-index.md) - Aufträge verwalten
- [Zahlungsarten](12-zahlungsarten.md) - Zahlungskonditionen definieren
