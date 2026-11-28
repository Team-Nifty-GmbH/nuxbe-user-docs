# Document Types

Document types define which documents can be filed in a [Personnel File](../7-human-resources/11-personnel-file.md), how long they stay locked and whether employees may upload them themselves. Nuxbe ships no document types. You create them yourself or let Nuxbe add the payroll records under § 8 BVV.

## Overview

1. Navigate to **Settings > Human Resources > Document Types**.

   ![List of document types with retention, owner upload, payroll record, required and active flags](../screenshots/218-document-types.jpg)

2. The table shows the name, the retention in years and the flags of each document type.

**Add payroll document types** creates the payroll records in one step. The list is under [Payroll Records](../7-human-resources/12-payroll-records.md).

## Create or Edit a Document Type

1. Click **New**, or **Edit** in a row.
2. Fill in the **Document Type** dialog:
   - **Name** and **Description**
   - **Allowed for**: the records the type may be used on, for example employees. Leave empty to allow the type everywhere.
   - **Retention in years**: between 1 and 100. Leave empty for documents without a retention lock.
   - **Owner may upload**: the employee may upload documents of this type in My Employee Profile for review
   - **Payroll record**: the type is a payroll record under § 8 BVV and is part of the audit export. A payroll record always needs a retention period.
   - **Required**: every employed record needs an approved document of this type. If it is missing, the employee appears in the personnel files widget.
   - **Is Active**: only active types are offered when uploading

   ![Document type dialog for the employment contract with six years of retention, payroll record and required switched on](../screenshots/219-edit-document-type.jpg)

3. Click **Save**.

## Delete a Document Type

Click **Delete** in the row. A document type that is already used by documents cannot be deleted. Set it to inactive instead.

## Related Topics

- [Personnel File](../7-human-resources/11-personnel-file.md): upload, review and version documents
- [Payroll Records](../7-human-resources/12-payroll-records.md): audit export and personnel file status
- [Settings](0-index.md): back to the settings overview
