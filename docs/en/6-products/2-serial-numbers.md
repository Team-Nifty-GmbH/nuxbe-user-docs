# Serial Numbers

A serial number identifies a single unit of a product, for example one cordless drill. For every serial number Nuxbe stores the product, the supplier serial number and the addresses the unit went to.

## Overview

1. Navigate to **Products > Serial Numbers**.

   ![Serial numbers list with product Akku-Bohrschrauber BS 18, the New button marked](../screenshots/242-serial-numbers-list.jpg)

2. The table shows these columns:
   - **Id**
   - **Avatar**: the product image
   - **Product**
   - **Serial Number**
   - **Contacts**: the addresses the serial number is assigned to, with quantity

Search, filters and sorting work as in all tables, see [Tables](../15-tables/0-index.md).

## How Serial Numbers Are Created

Serial numbers are created in two ways:

- **When posting stock.** If a product has serial numbers, the **New Stock Posting** dialog in the **Stock** tab also asks for serial number range, serial number and supplier serial number. Nuxbe creates the serial number with each posting. See [Stock](4-stock.md).
- **By hand in the serial number list**, for example for units a customer already owns.

Whether a product has serial numbers is set when the product is created through an import or the API. The product form has no switch for it.

## Create a Serial Number by Hand

1. In **Products > Serial Numbers**, click **New**.
2. Fill in the dialog:
   - **Product** (required). Products with active variants are not offered, only the variants themselves.
   - **Serial Number**
   - **Supplier Serial Number**
   - **Use Supplier Serial Number**: uses the supplier serial number as the serial number
   - **Purchase Price**
   - **Address** (required): the customer who has the unit
   - **Quantity**: preset to 1
3. Click **Save**.

![Dialog for creating a serial number for Akku-Bohrschrauber BS 18 with address Schreinerei Weißhaupt](../screenshots/247-create-serial-number.jpg)

Nuxbe creates a stock posting with quantity 0 in the default warehouse. Stock does not change.

> **Note:** In version 1.22.1, **Cancel** does not close this dialog. Reload the page if you want to leave without saving.

## View a Serial Number

Click a row in the list. The detail page shows product and serial number at the top and has two tabs:

- **General**: the **Serial Number**, below it **Customer** and **Quantity** for every assigned address, and the **Files** section for invoices, photos or test reports of this unit
- **Comments**

![Detail page of serial number BS18-00009 with customer Bäckerei Müller and quantity 1](../screenshots/248-serial-number-detail.jpg)

Use **Edit** to change the serial number.

> **Note:** In version 1.22.1 the page shows an error message after **Save**. The change is saved anyway; reload the page.

## Serial Number Ranges

Create sequential numbers with prefix and length under [Settings > Serial Number Ranges](../14-settings/40-serial-number-ranges.md). Ranges assigned to a product are offered in the **Serial Number Range** field of the **New Stock Posting** dialog.

## Related Topics

- [Stock](4-stock.md)
- [Product Details](3-product-detail.md)
- [Serial Number Ranges](../14-settings/40-serial-number-ranges.md)
