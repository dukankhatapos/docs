# Purchase

Record every stock you buy from a supplier. Dukan Khata then adds it to stock, updates prices, and tracks how much you owe the supplier.

## Record a purchase

1. Go to **Inventory > Purchase / Stock** and click the **add (+)** icon.
2. Fill in the top part:

    | Field | What to enter |
    |---|---|
    | **Supplier** | Who you bought from ([add a supplier](../parties/customers-suppliers.md) first if needed) |
    | **Reference No** | The supplier's bill number |
    | **Purchase By** | Who bought it |
    | **Purchase Date** | Date on the supplier's bill |
    | **Payment** | **Cash** (paid from the drawer), **Credit** (pay later) or **Card** (pick the bank account) |
    | **Due Date** | For credit: when you need to pay |

3. Add the products:
    - Scan or search the product.
    - Enter **Qty.**, **Purchase Price** and **Trade Price** (your selling price), pressing ++enter++ after each.
    - For batch items, enter the **Batch No.** and **Expiry Date** when asked.
4. Check **Total Qty** and **Total Amount** at the bottom, then click **Save**.

<div class="shot" markdown>:material-camera: **Screenshot:** the Purchase window with supplier details and a few products added. Save as `assets/images/stock/purchase-1.png`</div>

!!! info "Cash purchases and the drawer"
    A **Cash** purchase is paid out of today's drawer and shows at [day close](../daily-work/day-open-close.md). If the drawer doesn't have enough, Dukan Khata offers to add the shortfall as **Cash In from owner**.

!!! warning "Check before saving"
    A saved purchase cannot be edited. If you made a mistake, use a [purchase return](#return-stock-to-a-supplier) or message us on [WhatsApp](../support.md).

The purchase date cannot be in the future or too far in the past.

## View past purchases

In **Inventory > Purchase / Stock**, choose dates under **Filter By Date** and click **Load Record**. Each row shows the **Supplier**, **Total**, **Payment**, **Due Date** and **Status**. Click a purchase to view its items.

<div class="shot" markdown>:material-camera: **Screenshot:** the purchase list with date filter. Save as `assets/images/stock/purchase-2.png`</div>

## Return stock to a supplier

1. Open a new purchase with the same **Supplier**.
2. Search the product and enter a **minus** quantity, for example `-5`, then press ++enter++.
3. Answer **Yes** to *"return with purchase invoice?"*.
4. In **Purchase Return**, type the original purchase **reference no** and click **Search**.
5. Set the **Return Qty.** for each item, then click **Submit**.
6. **Save** the purchase. The stock goes down, and the supplier's balance is reduced (or they owe you a refund).

<div class="shot" markdown>:material-camera: **Screenshot:** the Purchase Return window with an invoice loaded. Save as `assets/images/stock/purchase-3.png`</div>

## Pay a supplier later

For **Credit** purchases, pay the supplier later from **Accounts > Customer / Supplier Ledger > Settle Account**. See [Payments](../parties/payments.md).
