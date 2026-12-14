# Storage Areas

Under **Settings > Products > Storage Areas** you divide a warehouse into zones, aisles, racks and bins. Stock can then be posted to a specific area, and the posting list shows where the goods are.

## Overview

1. Navigate to **Settings > Products > Storage Areas**.

   ![List of storage areas of Hauptlager Überlingen as a tree, from goods in via aisle A with racks and shelves to goods out](../screenshots/232-settings-storage-areas.jpg)

2. The table shows the areas as a tree: child areas are indented below their parent. Columns are **Code**, **Name**, **Storage Area Type**, **Warehouse**, **Parent**, **Is Storage Location**, **Is Active** and **Sort Number**.

## Create or Edit a Storage Area

1. Click **New** or **Edit** in the row of an area.
2. Fill in the **Storage Area** dialog:
   - **Warehouse** (required)
   - **Code** (required): the short identifier, for example "A-01-02". Each code may appear only once per warehouse.
   - **Name**: for example "Ebene 2"
   - **Storage Area Type**: Aisle, Container, Goods In, Goods Out, Packing, Quarantine, Rack, Shelf, Transit or Zone
   - **Parent**: the area this one belongs to, for example the rack of a shelf. It must be in the same warehouse.
   - **Sort Number**: sets the order in the list
   - **Is Storage Location**: only areas with this switch can hold stock. Leave it off for aisles and racks that only structure the warehouse.
   - **Active**: inactive areas are not offered for new postings, and Nuxbe takes no stock from them.
3. Click **Save**.

![Storage area dialog with code A-01-02, name Ebene 2, type Shelf and parent rack A-01](../screenshots/233-edit-storage-area.jpg)

## Special Storage Area Types

Most types only help with the overview. Only **Transit** has an effect on postings: goods on a transit area are on their way, and Nuxbe does not use them when it reserves, posts out or transfers stock for an order.

A **Quarantine** area can hold stock too if **Is Storage Location** is set. To keep Nuxbe from shipping from there, block the affected lot or set the area to inactive.

## Delete a Storage Area

Click **Delete** in the row and confirm. Areas that already have postings or that have child areas cannot be deleted.

## Related Topics

- [Warehouses](41-warehouses.md)
- [Stock](../6-products/4-stock.md)
- [Settings](0-index.md)
