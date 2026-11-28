# Offsetting in Payment Runs

When a supplier has several open invoices and a credit note, a payment run pays only the difference. Nuxbe combines all documents of one recipient into one position, deducts open credit notes and transfers the rest in a single booking.

## What a position is

A position is one transfer the bank executes. Documents share a position when they have the same contact and the same IBAN. Each position has:

- the recipient with name and IBAN
- the documents with their amounts, invoices negative and credit notes positive
- the amount, which is the sum of the documents
- the purpose

## Include credit notes in a run

1. Navigate to **Accounting > Money Transfer**.
2. Besides open purchase invoices, the list shows open supplier credit notes. The column **Order Type → Name** tells you what kind of document a row is.
3. Select the invoices you want to pay. You do not need to select credit notes, they are suggested automatically.
4. Open the menu of the selected rows and click **Create Payment Run**.

   ![Money transfer list with selected purchase invoices and the Create Payment Run action](../screenshots/199-money-transfer-create-payment-run.jpg)

A credit note appears in the list when it has an invoice number, is open and its payment type requires a manual transfer.

## Preview: one card per recipient

The [payment run preview](9-payment-run-preview.md) shows one card per recipient. Each card becomes one transfer.

![Preview with three recipients, credit notes and the purpose of each card](../screenshots/200-payment-run-preview-positions.jpg)

### Automatically suggested credit notes

If a supplier has open credit notes that are not part of any payment run yet, Nuxbe adds them to the supplier's card. They carry the badges **Credit note** and **Automatically suggested**. To keep a credit note out of the offset, click **Remove** in its row.

![Suggested credit note on the card of Holzbau Brenner GmbH](../screenshots/201-payment-run-preview-suggested-credit-note.jpg)

> **Note:** Credit notes are suggested for money transfers only, not for direct debits.

### Credit note larger than the invoices

A credit note is offset at most up to the sum of the invoices on the same card. Nuxbe leaves the rest open and shows below the credit note, for example, **€480.00 of €600.00 offset, the rest stays open**. You can offset the open rest in a later payment run.

![Capped credit note with the note about the open rest](../screenshots/202-payment-run-preview-capped-credit-note.jpg)

### Adjust amounts

- Each row has an amount field. An amount above the open amount of the document is reset to the open amount.
- **Apply Balance Amount** enters the open amount of the document.
- **Apply Discount Amount** only appears for documents with a cash discount and enters the discounted amount.
- After every change Nuxbe recalculates the credit note offset and the card total.

By default the preview proposes the open amount, or the discounted amount while the discount period is running.

### Purpose

The purpose lists the document numbers of the card, separated by commas. It is at most 140 characters long. If not all numbers fit, it holds as many complete numbers as there is room for, followed by the count of the missing documents in brackets, for example **(+4)**, and a reference of the position. A document number is never cut in half, so the recipient can still find their documents.

## Create the payment run

1. Check all cards and the grand total at the bottom.
2. Click **Create Payment Run** and confirm the dialog.

Nuxbe creates the payment run and opens the **Payment Runs** list. Rows with an amount of 0 are left out. A position whose sum points the wrong way (for a money transfer, a credit note without a matching invoice) is rejected with **A payment run position must not point against the direction of the run.**

## Fully offset positions

If the credit note covers the invoices exactly, the card total is €0.00 and there is nothing to transfer. Nuxbe settles the documents through a clearing account instead.

This needs:

- a **Clearing Ledger Account** in the [accounting settings](../14-settings/22-accounting-settings.md). Without it you see **Set a clearing ledger account before offsetting a credit note in full.**
- an expense ledger account on every contact of the position. Without it you see **Set an expense ledger account on every contact of a fully offset position.**

When the payment run is created, Nuxbe books every document of the position between the contact's expense ledger account and the clearing account. The booking text is **Offset within payment run** followed by the run number. The invoices then count as paid. For a capped credit note the rest stays open.

## Positions in the payment run

1. Navigate to **Accounting > Payment Runs**.
2. Click **Edit** on the payment run.

The dialog shows each position with recipient, IBAN and amount, and its documents below.

![Execute payment run dialog with one position and its three documents](../screenshots/203-execute-payment-run-positions.jpg)

- **Show** opens the document.
- **Delete** takes a document out of the run. Nuxbe recalculates the position. If it would then be €0.00 or point the wrong way, Nuxbe removes the whole position with all its documents. When no position is left, the payment run is deleted.

A fully offset position shows €0.00 and has no **Delete** button. It is already booked and cannot be changed.

![Fully offset position of Druckerei Albrecht KG with €0.00 and no Delete button](../screenshots/204-execute-payment-run-settled-position.jpg)

> **Note:** When you delete a payment run, only the documents of positions with an amount become open again. Documents of a fully offset position stay paid.

## Related Topics

- [Payment Run Preview](9-payment-run-preview.md): review cards and adjust amounts
- [Payment Runs](8-payment-runs.md): execute a payment run
- [Accounting Settings](../14-settings/22-accounting-settings.md): set the clearing ledger account
- [Ledger Accounts](../14-settings/19-ledger-accounts.md): create accounts
