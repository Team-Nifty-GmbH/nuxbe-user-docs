# Lots and Expiring Stock

For goods with a shelf life or manufacturer lots, you keep stock per lot. Every goods in of a lot tracked product belongs to exactly one lot, so Nuxbe knows the expiry date of all stock.

## Make a Product Lot Tracked

1. Open the product and click **Edit**.
2. In the **Attributes** section, tick **Is Lot Tracked**.
3. For goods with an expiry date, choose **FEFO** as **Stock Removal Strategy**. Nuxbe then always takes the lot that expires first.
4. Click **Save**.

The **Lots** tab now appears in the product detail view.

## Create Lots

1. Switch to the **Lots** tab and click **New**.

   ![Lots tab of the product Montagekleber MK 300 with three lots](../screenshots/239-product-lots.jpg)

2. Fill in the **Lot** dialog:
   - **Lot Number** (required)
   - **Supplier Lot Number**
   - **Country of Origin**
   - **Produced At** and **Expires At**
   - **Blocked At**: date and time of a block
   - **Description**
3. Click **Save**.

![Lot dialog with lot number MK-2702-B, supplier lot and expiry date](../screenshots/240-edit-lot.jpg)

Use **Edit** and **Delete** in the row to change or remove a lot.

## Post Stock with a Lot

In **New Stock Posting** and **Transfer Stock**, lot tracked products show the **Lot** field. Goods in without a lot are rejected. See [Stock](4-stock.md) for the steps.

## Block a Lot

As soon as a lot has a date under **Blocked At**, Nuxbe takes it out of use, even if the date is in the future:

- It is no longer offered for new postings and transfers.
- Orders no longer reserve or take stock from this lot.

The stock itself stays posted and remains visible in the **Stock** tab.

## Check Expiring Stock

Under **Products > Expiring Stock** you see, across all products, which remaining stock expires soon.

![Expiring stock list with time frame Days and 90 days, one lot of Montagekleber MK 300 in the main warehouse](../screenshots/241-expiring-stock.jpg)

1. Choose the **Time Frame**: **Today**, **This Week**, **This Month**, **This Quarter**, **This Year** or **Days**.
2. With **Days**, choose 7, 30, 90, 180 or 365 days from today in the field next to it.

The list shows product, lot, the lot's expiry date, warehouse, storage area and the **Remaining Stock** of each incoming posting. Stock whose lot has already expired stays in the list until it is posted out. Incoming postings that are fully sold or transferred do not appear.

## Related Topics

- [Stock](4-stock.md)
- [Product Details](3-product-detail.md)
