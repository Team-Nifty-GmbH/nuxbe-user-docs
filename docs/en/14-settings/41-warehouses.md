# Warehouses

Under **Settings > Products > Warehouses** you create the warehouses Nuxbe keeps stock in. A warehouse can be its own site or an area at the same site, for example an external store.

## Overview

1. Navigate to **Settings > Products > Warehouses**.

   ![List of warehouses with Hauptlager Überlingen and Außenlager Markdorf, the New button marked](../screenshots/230-settings-warehouses.jpg)

2. The table shows the **Name** of each warehouse. Use the column settings to show more columns.

## Create or Edit a Warehouse

1. Click **New** or **Edit** in the row of a warehouse.
2. Fill in the **Warehouse** dialog:
   - **Name**: the warehouse name, for example "Hauptlager Überlingen"
   - **Is Default**: Nuxbe uses the default warehouse when a posting or order position names no warehouse. There can only be one; switch it on for another warehouse and the previous one loses the mark.
   - **Requires Storage Area**: every goods in to this warehouse needs a storage area. Create the areas under [Storage Areas](59-storage-areas.md).
   - **Stock Removal Strategy**: FIFO, FEFO or LIFO. It applies to all products that have no strategy of their own.
3. Click **Save**.

![Warehouse dialog with name Hauptlager Überlingen, Is Default and Requires Storage Area switched on, strategy FIFO](../screenshots/231-edit-warehouse.jpg)

With **FIFO** Nuxbe takes from the oldest goods in first, with **LIFO** from the newest. **FEFO** takes the lot that expires first. More in [Stock](../6-products/4-stock.md).

## Delete a Warehouse

Click **Delete** in the row of the warehouse and confirm.

> **Note:** A warehouse that already has stock postings cannot be deleted. Nuxbe then reports that the warehouse has stock postings.

## Related Topics

- [Storage Areas](59-storage-areas.md)
- [Stock](../6-products/4-stock.md)
- [Print Layouts and Stock Postings](../4-orders/7-print-layouts.md)
- [Settings](0-index.md)
