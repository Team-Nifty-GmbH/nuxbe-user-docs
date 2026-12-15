# Payroll Records

From 1 January 2027, German employers have to keep their payroll records under § 8 of the Beitragsverfahrensverordnung (BVV) electronically, assigned to the employee and unchangeable. In Nuxbe these records live in the [Personnel File](11-personnel-file.md). This page explains how to create the matching document types, export the records for a pension insurance audit and find incomplete personnel files.

## Add the Payroll Document Types

1. Navigate to **Settings > Human Resources > Document Types**.
2. Click **Add payroll document types**.

   ![Document types with the Add payroll document types button marked](../screenshots/218-document-types.jpg)

Nuxbe creates the following document types for employees, each one a **Payroll record** with a retention of six years:

| Document type | Owner may upload | Required |
|---|---|---|
| Employment contract | no | yes |
| Proof of insurance exemption | no | no |
| Pension insurance exemption request | no | no |
| Declaration of other employments | yes | no |
| Working time records (Minimum Wage Act) | no | no |
| A1 certificate | no | no |
| Status determination | no | no |
| Notice from a social insurance agency | no | no |
| Proof of parenthood | yes | no |
| Residence and work permit | yes | no |
| Proof of health insurance | yes | yes |

The names are created in the language of the user who clicks the button. A type whose name already exists is skipped, so clicking twice changes nothing. You can adjust each type afterwards, see [Document Types](../14-settings/58-document-types.md). A payroll record always needs a retention period, so approved documents of these types are always locked.

## Export Payroll Records

In a pension insurance audit you hand over the records structured by year, document type and personnel number.

1. Navigate to **Human Resources > Employees**.
2. Click **Export payroll records**.

   ![Employee list with the Export payroll records button marked](../screenshots/215-export-payroll-records-button.jpg)

3. Choose the period the audit covers under **Document date**.

   ![Export payroll records dialog with the document date range](../screenshots/216-export-payroll-records-period.jpg)

4. Click **Export**.

You receive the file `payroll-records.zip`. It contains every approved document of a payroll record type whose document date lies in the period, including former employees and previous versions. Folders follow the pattern `year/document type/personnel number/file`. Without a personnel number the folder is named `ID` followed by the internal employee ID.

It also contains `index.csv` (UTF 8, semicolon separated) with one row per document: personnel number, employee, document type, document date, path in the ZIP file, SHA 256 checksum, **File intact** and **Replaced by** with the ID of the newer version.

> **Note:** For the checksum Nuxbe reads every file once more during the export, so a large export takes longer.

## Find Incomplete Personnel Files

The personnel file status widget for the [Dashboard](2-dashboard.md) under **Human Resources > Dashboard** shows up with the heading **Personnel files** and has two parts:

- **Missing required documents**: employed staff without an approved document of a required type, listed with the missing types. Only active types allowed for employees count. When every file is complete, it says **All personnel files are complete**.
- **Retention ended**: employees with documents whose retention period has passed, former employees included, with the number of documents. These documents are no longer locked and can be deleted.

![Dashboard with the Personnel files widget: two employees miss required documents, one employee has a document past its retention](../screenshots/220-hr-dashboard-personnel-costs.jpg)

Each name links to the employee. The widget is not on the dashboard by default. Add it with the pencil icon in the top right.

> **Note:** Adding the payroll document types and exporting payroll records each have their own permission. An update does not grant them to any existing role.

## Related Topics

- [Personnel File](11-personnel-file.md): upload, review and version documents
- [Document Types](../14-settings/58-document-types.md): required, payroll record and retention settings
