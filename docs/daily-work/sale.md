# Make a sale

The sale screen is built for the keyboard and barcode scanner. You can make a full sale without touching the mouse.

!!! note "Open the day first"
    If you see *"Business day is not open"*, press ++f9++ to [open the day](day-open-close.md).

<div class="shot" markdown>:material-camera: **Screenshot:** the full sale screen with a few items in the cart, labels pointing to the search box, cart, totals and buttons. Save as `assets/images/daily-work/sale-1.png`</div>

## Keyboard shortcuts

| Key | Action |
|---|---|
| ++f1++ | **Stash / Restore**: hold this sale, or bring back a held sale |
| ++f2++ | **Search Product** by name |
| ++f3++ | **Add Discount** to the whole bill |
| ++ctrl+d++ | Discount on the **selected item** only |
| ++f4++ | **Payment** |
| ++f5++ | **Clear Cart** |
| ++f6++ | **Daily Sales**: today's sales list |
| ++f7++ | **Cash In / Out** |
| ++f8++ | Jump to the **barcode / search box** |
| ++f9++ | **Day Open / Day Close** |
| ++f10++ | **Logout** |
| ++ctrl+q++ | **Qty Lock** on/off |
| ++ctrl+f++ | **Free Flow** on/off: lets you change the price for each item |

## Sell step by step

### 1. Add items

- **With a scanner:** scan the barcode. The item is found and the cursor moves to **Qty**.
- **By typing:** type part of the product name or barcode in the search box and pick it from the list.
- **Product search window:** press ++f2++ to search, then pick one or more products.

Type the **quantity** and press ++enter++. The item is added to the cart.

<div class="shot" markdown>:material-camera: **Screenshot:** the search box showing matching products as you type. Save as `assets/images/daily-work/sale-2.png`</div>

The panel on the right shows the selected product's **Stock**, **Trade Price**, brand, category and barcode.

!!! tip "Qty Lock: faster scanning"
    Turn on **Qty Lock** (++ctrl+q++) to add every scanned item with quantity **1**, without stopping at the Qty box. This is useful for supermarket-style scanning.

### 2. Change the cart

In each cart row:

- **+** / **−**: add or remove one
- **Delete** icon: remove the item

To empty the whole cart, press ++f5++.

### 3. Choose the customer (optional)

Most sales are to a walk-in customer, and you can leave the default. For a regular customer, pick them in **Customer**. You must choose the customer for a [credit (udhaar) sale](#credit-udhaar-sale).

To add a new customer from here, click **+** next to Customer and enter **Name**, **Phone**, **Address**, then **Save**.

### 4. Discount (optional)

- **Whole bill:** press ++f3++ and enter a percentage or an amount.
- **One item:** select the row and press ++ctrl+d++.

A discount can never be more than the item's price.

### 5. Take payment

Press ++f4++. The **Payments** window opens with the **Bill Amount**.

<div class="shot" markdown>:material-camera: **Screenshot:** the Payments window showing Cash selected, amount typed, and Change shown. Save as `assets/images/daily-work/sale-3.png`</div>

1. Choose the payment method:
    - ++f1++ **Cash**
    - ++f2++ **Credit**: added to the customer's account (udhaar)
    - ++f3++ **Card**: pick the bank account / card machine
2. Type the amount received and press ++enter++ (**Add Payment**).
3. For cash, **Change** shows what to give back.
4. Press ++ctrl+f++ or click **Finish**, then confirm.

**Split payment:** you can add more than one method, for example 1,000 cash + the rest on card. Add the first payment, choose the next method, and add the remaining amount. **Remaining** must reach 0 before you can finish.

### 6. Print the receipt

After finishing, Dukan Khata asks *"Do you want to print this invoice?"*

- **Yes**: prints the receipt
- **Preview**: shows it on screen first
- **Cancel**: no receipt

<div class="shot" markdown>:material-camera: **Screenshot:** a printed receipt. Save as `assets/images/daily-work/sale-4.png`</div>

## Credit (udhaar) sale

1. Select the **Customer** before payment.
2. In Payments, press ++f2++ **Credit**.
3. The customer's **credit limit**, **outstanding** and **available** balance are shown.
4. Add the amount. If it goes over their credit limit, you are warned and can still continue.

Only customers marked as **Creditor** can buy on credit. See [Customers & suppliers](../parties/customers-suppliers.md). To collect the money later, see [Payments](../parties/payments.md).

## Stash a sale and bring it back

Use this when a customer steps away mid-sale ("bhai, abhi aata hun") and you want to serve the next customer.

- **Stash:** with items in the cart, press ++f1++ and confirm. The cart is saved and cleared.
- **Restore:** with an **empty** cart, press ++f1++ and pick the stashed sale from the list.
- **Delete:** in the same list, click the delete icon or press ++del++ to remove a stashed sale the customer will not come back for.

<div class="shot" markdown>:material-camera: **Screenshot:** the list of stashed sales with the delete icon. Save as `assets/images/daily-work/sale-5.png`</div>

!!! warning
    Stashed sales must be finished or deleted before you can [close the day](day-open-close.md).

## Messages you may see

| Message | What to do |
|---|---|
| *"… not found"* | That barcode is not saved on any product. [Add it to the product](../stock/items.md). |
| *"… is inactive"* | The product is switched off. Turn **Active** back on in Products. |
| *"Insufficient stock"* | Stock is lower than the quantity. Check the stock, or record the [purchase](../stock/purchase.md) first. |
| Invalid price | The sale price cannot be zero or below the cost price. |
| *"Business day is not open"* | Press ++f9++ to [open the day](day-open-close.md). |
| Day *(overdue)* | The closing time has passed. [Close the day](day-open-close.md#closing-time) before selling. |
