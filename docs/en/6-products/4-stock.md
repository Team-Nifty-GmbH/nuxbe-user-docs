# Stock

You view and post a product's stock in the **Stock** tab of the product detail view. Every movement is a stock posting: a positive quantity for goods in, a negative quantity for goods out. The stock of a warehouse is the sum of all postings of this product in that warehouse.

Set up warehouses and storage areas first under [Settings > Products > Warehouses](../14-settings/41-warehouses.md) and [Settings > Products > Storage Areas](../14-settings/59-storage-areas.md).

## View the Stock of a Product

1. Open the product under **Products > Products**.
2. Switch to the **Stock** tab.

   ![Stock tab with the warehouse list on the left and the stock postings on the right, the New Stock Posting and Transfer Stock buttons marked](../screenshots/235-product-stock.jpg)

On the left, every warehouse is listed with the product's current **Stock**. On the right are the individual postings with these columns:

- **Warehouse** and **Storage Area** the posting went to
- **Lot**, if the product is lot tracked
- **Posting**: goods in shown in green, goods out in red
- **Description**: the text you entered when posting; for postings from orders, the order number
- **Stock**: the stock in that warehouse after this posting
- **Created At** and **Created By**

Click a warehouse on the left and the table on the right shows only that warehouse's postings. Remove the filter with the cross on the filter badge above the table.

![Warehouse Hauptlager Überlingen selected, the posting list filtered to that warehouse](../screenshots/236-stock-filtered.jpg)

> **Note:** The posting table is wider than the page. If the **New Stock Posting** and **Transfer Stock** buttons are outside the visible area, scroll the page to the right.

Postings that come from an order have a **View Order** button in the **Actions** column. It opens that order.

## Post Stock

To post goods in, for example a delivery without a purchase order, or to post goods out:

1. In the **Stock** tab, click **New Stock Posting**.
2. Select the **Warehouse**. The warehouse you selected on the left is preset, otherwise the default warehouse.
3. Select the **Storage Area**. Only active areas of that warehouse that are marked as storage location are offered. If the warehouse requires a storage area, the field is mandatory for goods in.
4. For lot tracked products, select the **Lot**. It is mandatory for goods in. Blocked lots are not offered.
5. Enter the quantity under **Posting**: positive for goods in, negative for goods out.
6. Optionally enter the **Purchase Price** per unit and a **Description**.
7. Click **Save**.

![New stock posting dialog with warehouse, storage area WE, posting 1200, purchase price and description](../screenshots/237-new-stock-posting.jpg)

For products with serial numbers, the dialog also shows **Serial Number Range**, **Serial Number**, **Supplier Serial Number** and the **Use Supplier Serial Number** switch. With the switch on, Nuxbe uses the supplier serial number as the serial number. See [Serial Numbers](2-serial-numbers.md).

> **Note:** For variant products, Nuxbe posts stock only on the individual variants, not on the parent product.

## Transfer Stock

**Transfer Stock** moves goods from one storage area to another, in the same warehouse or into a different one. Nuxbe posts goods out at the source and goods in at the target, both with the purchase price and lot of the original posting.

1. In the **Stock** tab, click **Transfer Stock**.
2. Select the **Warehouse** the goods come from and the **Source Storage Area**.
3. Select the **Target Warehouse** and the **Target Storage Area**. Only active areas marked as storage location can be a target.
4. For lot tracked products, select the **Lot**.
5. Enter the quantity in the **Amount** field and optionally a **Description**.
6. Click **Save**.

![Transfer stock dialog from A-01-02 to A-01-01 in Hauptlager Überlingen, 500 pieces](../screenshots/238-transfer-stock.jpg)

If the source holds less free stock than the requested quantity, Nuxbe stops and reports that the source storage area does not hold enough stock. Goods on **Transit** areas and on inactive areas do not count.

## Which Stock Nuxbe Takes

When Nuxbe posts goods out for an order or transfers stock, it picks the incoming postings to take from by the **Stock Removal Strategy**:

- **FIFO**: oldest goods in first
- **LIFO**: newest goods in first
- **FEFO**: the lot that expires first; goods without an expiry date come last

You set the strategy on the product in the **General** tab. If nothing is set there, the warehouse's strategy applies, and without one FIFO. Nuxbe skips blocked lots, inactive storage areas and transit areas.

## Stock Fields on the Product

In the **General** tab of the product, these fields in the **Attributes** section control stock behaviour:

![Attributes section of a product, Is Lot Tracked and Stock Removal Strategy marked](../screenshots/234-product-stock-attributes.jpg)

- **Is NOS**: the product may go below zero. If stock is missing, Nuxbe posts the rest anyway instead of stopping with a message.
- **Is Lot Tracked**: every goods in needs a lot. The **Lots** tab appears. See [Lots and Expiring Stock](5-lots.md).
- **Stock Removal Strategy**: FIFO, LIFO or FEFO for this product, see above.
- **Min Shelf Life Days**: stored on the product. Nuxbe itself does not evaluate the field when posting.

Whether a product has serial numbers cannot be switched in the interface. It is set when the product is created through an import or the API.

## Stock from Orders

Whether delivery notes, invoices or purchase orders change stock automatically is set per order type. See [Print Layouts and Stock Postings](../4-orders/7-print-layouts.md).

## Related Topics

- [Lots and Expiring Stock](5-lots.md)
- [Serial Numbers](2-serial-numbers.md)
- [Warehouses](../14-settings/41-warehouses.md)
- [Storage Areas](../14-settings/59-storage-areas.md)
