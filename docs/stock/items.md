# Items

Everything you sell is a **product**. Each product has a price, stock and (optionally) a barcode.

All of this is in the main menu (admin) under **Inventory**.

## Add a product

1. Go to **Inventory > Products**.
2. Click the **add (+)** icon at the top right.
3. Fill in the product:

    | Field | What to enter |
    |---|---|
    | **Barcode** | Scan it with the scanner, or type it. **Scan Barcode** uses a webcam. **Create Barcode** makes a new barcode for loose items. |
    | **Description** | Product name as it should appear on the receipt, e.g. *Lays Classic 50g* |
    | **Brand** / **Category** | For grouping and reports |
    | **Unit** | Pieces, Kilograms, Packets… |
    | **Cost Price** | What you pay the supplier |
    | **Trade Price** | Your selling price. It cannot be lower than the cost price. |
    | **Stock** | Quantity you have now |
    | **Reorder** | Low-stock level: when stock falls to this number, it is time to reorder |
    | **Allow Batch** | Tick for items with **expiry dates** (medicines, food). See [Batches](#batches-and-expiry-dates). |
    | **Active** | Untick to stop selling it without deleting it |

4. Click **Save**.

<div class="shot" markdown>:material-camera: **Screenshot:** the Product window filled in for a sample item. Save as `assets/images/stock/items-1.png`</div>

!!! tip "Prices"
    The sale screen uses the **Trade Price**. You can update it any time, or when you record a [purchase](purchase.md) at a new price.

## Import many products from Excel

Use this to enter all your products at once when you start.

1. Go to **Inventory > Products** and click **Import**.
2. Save the **sample file** to see the format, and fill your products in Excel:

    | productname | barcode | brandname | categoryname | unitname | tradeprice | stock | costprice |
    |---|---|---|---|---|---|---|---|
    | Coca Cola 500ml | 5449000000996 | Coca Cola | Beverages | Pieces | 120 | 48 | 100 |
    | Basmati Rice | 8964000123457 | Guard | Grocery | Kilograms | 380 | 25.5 | 340 |

    Only **productname** and **tradeprice** are required. New brands, categories and units are created automatically.

3. Choose your file. Dukan Khata checks every row and shows any problems.
4. Confirm to import.

<div class="shot" markdown>:material-camera: **Screenshot:** the Import window showing checked rows before import. Save as `assets/images/stock/items-2.png`</div>

## Find, edit or remove a product

- **Search:** type in the search box at the top. Use the dropdown to show **Active**, **Inactive** or **All** products.
- **Edit:** click the edit icon on the row, change the details, then **Save**.
- **Delete:** click the delete icon. A product that has already been sold or purchased cannot be deleted. Untick **Active** instead.

<div class="shot" markdown>:material-camera: **Screenshot:** the Product List with search box, status filter and edit / delete icons. Save as `assets/images/stock/items-3.png`</div>

## Categories and brands

**Inventory > Category** and **Inventory > Brand** let you add, rename or remove categories and brands. Reports can be filtered by them.

## Batches and expiry dates

For products with **Allow Batch** ticked, each purchase is stored as a **batch** with a **Batch No.** and **Expiry Date**.

- When selling, Dukan Khata picks the batch for you. To choose the batch yourself, press ++ctrl+b++ on the sale screen.
- In **Products**, click the batch icon on the row to see each batch's stock and expiry date.

<div class="shot" markdown>:material-camera: **Screenshot:** the product batches window showing batch numbers and expiry dates. Save as `assets/images/stock/items-4.png`</div>

## Correct the stock (stock adjustment)

When the stock in Dukan Khata does not match the shelf (stock count, expired or damaged items, theft):

1. Go to **Inventory > Stock Adjustment** and click the **add (+)** icon.
2. Enter a **Reference No.** and **Remarks**.
3. Search the product. The **System Stock** is shown.
4. Enter the **Actual Stock** you counted, or the **Adjust Qty.** (plus or minus).
5. Choose the **Adjustment Type**: Audit, Expired, Damage, Shortage, Excess, Theft or Other.
6. Add more products if needed, check the **Stock In / Stock Out / Net Adjustment Value** totals, and click **Save**.

<div class="shot" markdown>:material-camera: **Screenshot:** the Stock Adjustment window with a few products and the totals panel. Save as `assets/images/stock/items-5.png`</div>
