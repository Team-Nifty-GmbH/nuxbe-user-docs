# Accounting Settings

Configure general accounting behaviour such as automatic transaction assignment and reminder dispatch.

## Open Accounting Settings

1. Navigate to **Settings > Accounting > Accounting Settings**.

   ![Accounting settings](../screenshots/70-settings-accounting-settings.png)

2. The form contains:
   - **Auto-accept secure transaction assignments** - Automatically accept assignments when a match is certain
   - **Send reminders automatically** - Dispatch payment reminders without manual confirmation

## Clearing Ledger Account

**Clearing Ledger Account** is the ledger account Nuxbe uses to settle fully offset positions of a payment run. When a credit note covers a supplier's invoices exactly, there is nothing to transfer. Nuxbe then books every document between the contact's expense ledger account and this account.

Without a clearing ledger account Nuxbe rejects such positions. See [Offsetting in Payment Runs](../5-accounting/10-offsetting-in-payment-runs.md).

![Clearing Ledger Account field in the accounting settings](../screenshots/205-accounting-settings-clearing-ledger-account.jpg)

## Save Changes

1. Toggle the options as needed.
2. Click **Save**.

## Related Topics

- [Accounting](../5-accounting/0-index.md) - Use the accounting module
- [Settings](0-index.md) - Back to the settings overview
- [Offsetting in Payment Runs](../5-accounting/10-offsetting-in-payment-runs.md): offset credit notes in payment runs
