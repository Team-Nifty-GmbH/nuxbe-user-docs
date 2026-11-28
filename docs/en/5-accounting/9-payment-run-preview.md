# Payment Run Preview

The payment run preview lets you review the payments before Nuxbe creates the payment run. It groups the documents of each recipient into one card. Each card becomes one payment to the bank.

## Open the Preview

1. Navigate to **Accounting > Money Transfer** or **Accounting > Direct Debit**.
2. Select the documents you want to pay or collect.
3. Open the menu of the selected rows and click **Create Payment Run**.

   ![Payment run preview with one card per recipient](../screenshots/200-payment-run-preview-positions.jpg)

## Review the Cards

Documents with the same contact and the same IBAN end up on the same card. Each card shows:

- the name and IBAN of the recipient at the top
- per document the document number, **Total Gross Price**, **Balance** and the amount field
- the card total at the bottom right
- the **Purpose** in the footer

Credit notes carry the badge **Credit note**. For money transfers Nuxbe adds open credit notes of the same supplier by itself and marks them **Automatically suggested**. [Offsetting in Payment Runs](10-offsetting-in-payment-runs.md) explains how the offset works.

Below all cards you see the number of transfers and the grand total.

## Change Amounts

- Enter a different amount in the amount field. Nuxbe does not accept more than the open amount of the document.
- **Apply Balance Amount** enters the open amount.
- **Apply Discount Amount** enters the discounted amount. The button only appears for documents with a cash discount.
- **Remove** takes the document out of the preview. An empty card disappears. If you remove all documents, you return to the list.

## Create the Payment Run

1. Click **Create Payment Run**.
2. Confirm the dialog with **Yes**.

Nuxbe creates the payment run and opens the **Payment Runs** list. For direct debits there is one payment run per mandate type. **Cancel** returns to the list without a payment run.

## Related Topics

- [Offsetting in Payment Runs](10-offsetting-in-payment-runs.md): offset credit notes against invoices
- [Payment Runs](8-payment-runs.md) - Create and manage payment runs
- [Transfers](7-transfers.md) - Individual bank transfers
- [Accounting](0-index.md) - Back to the accounting overview
