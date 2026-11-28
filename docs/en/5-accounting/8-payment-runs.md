# Payment Runs

In the **Payment Runs** section you combine multiple payments (direct debits or transfers) into batch payments.

## Overview

1. Navigate to **Accounting > Payment Runs**.

   ![Payment runs list](../screenshots/31-payment-runs-list.png)

2. The table shows all payment runs with status and number of included payments.

## Create a New Payment Run

You create a payment run from the list of open documents.

1. Navigate to **Accounting > Money Transfer** or **Accounting > Direct Debit**.
2. Select the documents for the run.
3. Open the menu of the selected rows and click **Create Payment Run**.
4. Review the [payment run preview](9-payment-run-preview.md) and click **Create Payment Run** there.

Nuxbe groups the documents per recipient into positions and offsets open credit notes. See [Offsetting in Payment Runs](10-offsetting-in-payment-runs.md).

## Execute a Payment Run

1. Click **Edit** on the payment run.
2. The dialog shows each position with recipient, IBAN and amount, and its documents below. **Delete** takes a document out, **Show** opens it.

   ![Execute payment run dialog with positions and documents](../screenshots/203-execute-payment-run-positions.jpg)

3. Select the **Account** and the **Execution Date**.
4. Click **Execute Payment Run**.

## Related Topics

- [Direct Debits](6-direct-debits.md) - Manage individual direct debits
- [Transfers](7-transfers.md) - Manage individual transfers
- [Offsetting in Payment Runs](10-offsetting-in-payment-runs.md): offset credit notes against invoices
- [Accounting](0-index.md) - Back to the accounting overview
