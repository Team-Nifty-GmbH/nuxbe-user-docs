# Personnel File

The **Personnel file** tab of an employee holds their documents with document type, document date and retention period. An approved document with a retention period cannot be deleted until that period has ended. Employees see their own personnel file in **My Employee Profile** and can upload documents there for review.

You define which document types exist and how long they are kept under [Settings > Human Resources > Document Types](../14-settings/58-document-types.md).

## Open the Personnel File

1. Navigate to **Human Resources > Employees** and open the employee.
2. Click the **Personnel file** tab.

   ![Personnel file of Jonas Keller with five documents, the Upload button is marked](../screenshots/211-personnel-file-upload.jpg)

The table shows **Name**, **Document Type**, **Document Date**, **Review State** (Pending, Approved or Rejected), **Review Note**, **Retain Until** and **Created At**.

## Upload a Document

1. Click **Upload**.
2. Fill in the **Upload document** dialog:
   - **Document Type**: the active document types allowed for employees
   - **Document date**: the date of the document, for example the day the contract was signed
   - **Name**: leave empty to use the file name
   - **File**: PDF, JPG or PNG

   ![Upload document dialog with document type, document date, name and file](../screenshots/212-upload-document.jpg)

3. Click **Upload**.

If you are allowed to review documents, your upload is approved right away. Every other upload stays **Pending** until someone reviews it.

## Retention Period

As soon as a document is approved, Nuxbe sets **Retain until** to the end of the year of the document date plus the retention years of the document type. An employment contract dated 28 November 2023 with six years of retention therefore stays locked until 31 December 2029.

While the period runs:

- the row has no **Delete** button,
- Nuxbe refuses to permanently delete the employee before anything is removed,
- the period can only be extended. Click **Extend retention** in the row and pick a later date under **Retain until**.

Pending and rejected documents carry no lock. Document types without a retention period do not lock either.

## Review a Document

Pending documents show a **Review** button in their row.

1. Click **Review**.
2. Enter a **Note** if needed. The employee sees it, for example as the reason for a rejection.

   ![Review document dialog with a note field and the Reject and Approve buttons](../screenshots/213-review-document.jpg)

3. Click **Approve** or **Reject**.

## Upload a New Version

An approved document is never overwritten. To correct it, upload a new version:

1. Click **New version** in the row of the document. The button appears only on approved documents that have not been replaced yet and whose document type is active.
2. The **Upload document** dialog opens with the document type fixed. Choose the document date and the file and click **Upload**.

The old version keeps its approval and its lock and is linked to the new one. Nuxbe stores a checksum of every file, so it can later tell whether a stored file is still unchanged.

## Download Documents

- **Download** in a row downloads that document.
- **Download all** above the table downloads all documents of the employee as a ZIP file.
- In the employee list, select several employees and choose **Download documents** from the arrow button at the top left of the table. The ZIP file is structured by employee, year and document type.

  ![Employee list with selected employees and the Download documents action](../screenshots/217-download-documents.jpg)

## Delete a Document

The **Delete** button appears only on documents without a running lock: pending, rejected or expired ones. The personnel files widget shows which employees have expired documents (see [Payroll Records](12-payroll-records.md)).

## Personnel File in My Employee Profile

Employees open their own file under **Human Resources > My Employee Profile** on the **Personnel file** tab.

![Personnel file tab in My Employee Profile with the Upload button](../screenshots/214-my-profile-personnel-file.jpg)

They can download their documents there and submit new ones with **Upload**. Only document types with **Owner may upload** are offered. Every upload stays **Pending** until HR reviews it. The **Review Note** is visible to the employee.

> **Note:** The **Personnel file** tabs and the actions to upload, review, update, delete and download documents have their own permissions. An update does not grant them to any existing role. An administrator grants them under **Settings > Permissions**.

## Related Topics

- [Payroll Records](12-payroll-records.md): records under § 8 BVV, export for a pension insurance audit, personnel file status
- [Document Types](../14-settings/58-document-types.md): set up document types and retention periods
- [Employee Details](7-employee-detail.md): all tabs of an employee
