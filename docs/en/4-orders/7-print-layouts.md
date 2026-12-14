# Print Layouts and Stock Postings

A print layout is a document template Nuxbe turns into a PDF: invoice, delivery note, order confirmation and so on. The order type decides which layouts an order offers. It is also where you set which documents reserve or post stock.

## Available Print Layouts

Nuxbe ships these layouts for orders:

| Layout | Use |
|---|---|
| **Offer** | Offer to the customer |
| **Order confirmation** | Confirmation of an order |
| **Delivery note** | Document accompanying the delivery |
| **Proforma invoice** | Invoice for information, without an invoice number |
| **Invoice** | Invoice with invoice number |
| **Final invoice** | Closing invoice of an order with split orders |
| **Refund** | Credit note for an invoice |
| **Retoure** | Return document |
| **Cancellation confirmation** | subscriptions only |
| **Supplier order** | purchase types only, as the only layout |

Installed extensions can add further layouts.

Nuxbe hides layouts that do not fit the order at the moment:

- If an order has split orders, **Invoice** is dropped. **Final invoice** only appears once every split order has an invoice number. Credit notes and returns do not count as split orders here.
- **Final invoice** exists only for order types of the type Order.
- A split order of a collective order offers neither invoice nor final invoice.

## Set the Print Layouts of an Order Type

1. Navigate to **Settings > Orders > Order Types**.
2. Click **Edit** on the order type.
3. Under **Print Layouts**, select every layout orders of this type should offer.
4. Under **Post stock**, select the layouts whose creation should post stock out, typically the **Delivery note**.
5. Under **Reserve stock**, select the layouts whose creation should only reserve stock, for example the **Order confirmation**.
6. Click **Save**.

![Order type Order with print layouts Invoice, Proforma invoice, Order confirmation and Delivery note, Post stock on the delivery note and Reserve stock on the order confirmation](../screenshots/243-order-type-print-layouts.jpg)

If a layout is in both fields, Nuxbe posts. If **Print Layouts** is empty, the order type offers no documents.

The texts above and below the positions are set in the same form in **Document Header** and **Document Footer**, see [Order Types](../14-settings/11-order-types.md).

## View and Create a Document

The order has two buttons for this:

- **Preview** opens a list of the layouts. A click shows the document in a window, with **Download** as PDF. A preview changes nothing on the order and posts no stock.
- **Create Documents** opens a dialog with one row per layout and the columns **Email**, **Download**, **Preview** and **Force Create**. If printers are set up, a **Print** column is added. **Continue** creates the selected documents. Details are in [Order Details](2-order-detail.md).

![Preview of the delivery note for order 1 with three positions](../screenshots/249-print-preview-delivery-note.jpg)

**Invoice**, **Final invoice** and **Refund** assign the invoice number and invoice date the first time they are created and lock the order. An order in draft state moves to open. If the layout is listed under **Post stock** or **Reserve stock** on the order type, Nuxbe also posts or reserves stock as described in the next section.

How a layout looks (logo, address, font, footer) is designed with the **Print Layout Editor** extension under **Settings > System > Print Layouts**, if it is installed. It has its own guide in the knowledge base.

## Post Stock through Documents

When you create a document listed under **Post stock** or **Reserve stock** on the order type, Nuxbe handles every position with a product like this:

1. Nuxbe takes the open quantity of the position: ordered quantity minus what has already been posted for it. A second delivery note for the same order does not post twice.
2. It posts in the position's warehouse. If the position has none, Nuxbe uses the default warehouse.
3. With **Reserve stock**, Nuxbe holds the quantity for this order. Reserved stock is no longer available to other orders and transfers, but stays in the stock figure.
4. With **Post stock**, Nuxbe first posts out the reserved quantity, then the rest by the product's stock removal strategy (FIFO, LIFO or FEFO), with storage area and lot of the incoming postings it takes from.

If there is not enough free stock, Nuxbe stops and does not create the document. The message names warehouse and product. The exception are products with **Is NOS**: Nuxbe posts the missing rest anyway and stock goes negative.

> **Note:** Nuxbe posts every position with a product, services included. Set **Is NOS** on services and other products without stock, otherwise creating the document stops with the missing stock message.

You see the postings in the product's **Stock** tab. They carry the order number in the description, and **View Order** leads back to the order.

![Stock postings of the assembly glue from order 1, two postings out from two lots with the View Order button](../screenshots/246-stock-posting-from-order.jpg)

### Which Order Types Move Stock

| Order type | Effect |
|---|---|
| Order, Offer, Split Order, Collective Order, Pos | goods out or reservation |
| Purchase, Retoure | goods in, only through **Post stock**; **Reserve stock** has no effect |
| Refund, Subscription, Purchase Subscription, Purchase Refund | no stock posting |

> **Note:** Goods in from a purchase or return are posted without storage area and without lot. For a warehouse with **Requires Storage Area** and for lot tracked products, Nuxbe rejects that posting. Post such goods in on the product with **New Stock Posting**.

## Choose the Warehouse of a Position

If there is more than one warehouse, the position dialog shows the **Warehouse** field once a product is selected. Open the dialog in the order with **Add Detailed** or on an existing position.

![Position dialog for Akku-Bohrschrauber BS 18 with the Warehouse field](../screenshots/244-order-position-warehouse.jpg)

With only one warehouse the field is hidden and Nuxbe always posts there.

## Example: Reserve with the Order Confirmation

On the order type **Order**, the order confirmation is under **Reserve stock** and the delivery note under **Post stock**.

1. Open the order and click **Create Documents**.
2. In the **Order confirmation** row, tick **Download** and click **Continue**.

   ![Create Documents dialog, Download ticked in the Order confirmation row](../screenshots/245-create-documents-stock.jpg)

3. Nuxbe reserves the quantities of all positions. When the goods are ready to ship, create the **Delivery note** the same way. Only then does Nuxbe post the stock out.

## Related Topics

- [Order Details](2-order-detail.md)
- [Order Types](../14-settings/11-order-types.md)
- [Stock](../6-products/4-stock.md)
- [Printers](../14-settings/56-printers.md)
