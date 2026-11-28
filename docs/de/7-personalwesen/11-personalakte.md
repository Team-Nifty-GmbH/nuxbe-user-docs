# Personalakte

Im Tab **Personalakte** eines Mitarbeiters liegen seine Dokumente mit Dokumentart, Dokumentdatum und Aufbewahrungsfrist. Ein geprüftes Dokument mit Aufbewahrungsfrist lässt sich bis zum Ende dieser Frist nicht löschen. Mitarbeiter sehen ihre eigene Personalakte in **Mein Mitarbeiterprofil** und können dort Dokumente zur Prüfung hochladen.

Welche Dokumentarten es gibt und wie lange sie aufbewahrt werden, legen Sie unter [Einstellungen > Personalwesen > Dokumentarten](../14-einstellungen/58-dokumentarten.md) fest.

## Personalakte öffnen

1. Navigieren Sie zu **Personalwesen > Mitarbeiter** und öffnen Sie den gewünschten Mitarbeiter.
2. Klicken Sie auf den Tab **Personalakte**.

   ![Personalakte von Jonas Keller mit fünf Dokumenten, die Schaltfläche Hochladen ist markiert](../screenshots/251-personalakte-hochladen.jpg)

Die Tabelle zeigt **Name**, **Dokumentart**, **Dokumentdatum**, **Prüfstatus** (Ausstehend, Genehmigt oder Abgelehnt), **Prüfnotiz**, **Aufbewahren bis** und **Erstellt am**.

## Dokument hochladen

1. Klicken Sie auf **Hochladen**.
2. Füllen Sie das Fenster **Dokument hochladen** aus:
   - **Dokumentart**: zur Auswahl stehen die aktiven Dokumentarten, die für Mitarbeiter erlaubt sind
   - **Dokumentdatum**: das Datum des Dokuments, zum Beispiel das Datum der Vertragsunterschrift
   - **Name**: leer lassen, um den Dateinamen zu verwenden
   - **Datei**: PDF, JPG oder PNG

   ![Fenster Dokument hochladen mit Dokumentart, Dokumentdatum, Name und Datei](../screenshots/252-dokument-hochladen.jpg)

3. Klicken Sie auf **Hochladen**.

Wenn Sie Dokumente prüfen dürfen, ist Ihr Upload sofort genehmigt. Alle anderen Uploads stehen auf **Ausstehend**, bis jemand sie prüft.

## Aufbewahrungsfrist

Sobald ein Dokument genehmigt ist, setzt Nuxbe **Aufbewahren bis** auf das Jahresende des Dokumentdatums plus die Aufbewahrungsjahre der Dokumentart. Ein Arbeitsvertrag vom 28.11.2023 mit sechs Jahren Aufbewahrung bleibt also bis 31.12.2029 gesperrt.

Solange die Frist läuft:

- fehlt in der Zeile die Schaltfläche **Löschen**,
- lehnt Nuxbe das endgültige Löschen des Mitarbeiters ab, bevor irgendetwas entfernt wird,
- lässt sich die Frist nur verlängern. Klicken Sie dazu in der Zeile auf **Aufbewahrung verlängern** und wählen Sie ein späteres Datum unter **Aufbewahren bis**.

Ausstehende und abgelehnte Dokumente haben keine Sperre. Dokumentarten ohne Aufbewahrungsfrist sperren ebenfalls nicht.

## Dokument prüfen

Bei ausstehenden Dokumenten erscheint in der Zeile die Schaltfläche **Prüfen**.

1. Klicken Sie auf **Prüfen**.
2. Tragen Sie bei Bedarf eine **Notiz** ein. Der Mitarbeiter sieht sie, zum Beispiel als Grund für eine Ablehnung.

   ![Fenster Dokument prüfen mit Notizfeld und den Schaltflächen Ablehnen und Genehmigen](../screenshots/253-dokument-pruefen.jpg)

3. Klicken Sie auf **Genehmigen** oder **Ablehnen**.

## Neue Version hochladen

Ein genehmigtes Dokument wird nicht überschrieben. Für eine Korrektur laden Sie eine neue Version hoch:

1. Klicken Sie in der Zeile des Dokuments auf **Neue Version**. Die Schaltfläche erscheint nur bei genehmigten Dokumenten, die noch nicht ersetzt wurden und deren Dokumentart aktiv ist.
2. Das Fenster **Dokument hochladen** öffnet sich mit fester Dokumentart. Wählen Sie Dokumentdatum und Datei und klicken Sie auf **Hochladen**.

Die alte Version bleibt mit ihrer Genehmigung und ihrer Sperre erhalten und ist mit der neuen verknüpft. Nuxbe speichert zu jedem Dokument eine Prüfsumme der Datei. Damit lässt sich später feststellen, ob die gespeicherte Datei noch unverändert ist.

## Dokumente herunterladen

- **Herunterladen** in einer Zeile lädt das einzelne Dokument.
- **Alle herunterladen** über der Tabelle lädt alle Dokumente des Mitarbeiters als ZIP Datei.
- In der Mitarbeiterliste markieren Sie mehrere Mitarbeiter und wählen über das Pfeilsymbol links oben in der Tabelle **Dokumente herunterladen**. Die ZIP Datei ist nach Mitarbeiter, Jahr und Dokumentart gegliedert.

  ![Mitarbeiterliste mit markierten Mitarbeitern und der Aktion Dokumente herunterladen](../screenshots/257-dokumente-herunterladen.jpg)

## Dokument löschen

Die Schaltfläche **Löschen** erscheint nur bei Dokumenten ohne laufende Sperre, also bei ausstehenden, abgelehnten oder abgelaufenen Dokumenten. Welche Mitarbeiter abgelaufene Dokumente haben, zeigt das Widget **Status der Personalakten** (siehe [Entgeltunterlagen](12-entgeltunterlagen.md)).

## Personalakte in Mein Mitarbeiterprofil

Mitarbeiter öffnen ihre eigene Akte unter **Personalwesen > Mein Mitarbeiterprofil** im Tab **Personalakte**.

![Tab Personalakte in Mein Mitarbeiterprofil mit der Schaltfläche Hochladen](../screenshots/254-mein-profil-personalakte.jpg)

Dort können sie ihre Dokumente herunterladen und über **Hochladen** neue Dokumente einreichen. Zur Auswahl stehen nur Dokumentarten mit **Eigener Upload erlaubt**. Jeder Upload steht auf **Ausstehend**, bis die Personalabteilung ihn prüft. Die **Prüfnotiz** ist für den Mitarbeiter sichtbar.

> **Hinweis:** Die Tabs **Personalakte** und die Aktionen zum Hochladen, Prüfen, Ändern, Löschen und Herunterladen haben eigene Berechtigungen. Bei einem Update werden sie keiner bestehenden Rolle zugewiesen. Ein Administrator vergibt sie unter **Einstellungen > Berechtigungen**.

## Weiterführende Themen

- [Entgeltunterlagen](12-entgeltunterlagen.md): Unterlagen nach § 8 BVV, Export für die Betriebsprüfung, Status der Personalakten
- [Dokumentarten](../14-einstellungen/58-dokumentarten.md): Dokumentarten und Aufbewahrungsfristen einrichten
- [Mitarbeiterdetails](7-mitarbeiter-detail.md): Übersicht aller Tabs eines Mitarbeiters
