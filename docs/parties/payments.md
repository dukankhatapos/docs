# Payments

Use this page to **collect money** from credit customers and **pay suppliers** for credit purchases.

## Check a balance (ledger)

1. Go to **Accounts > Customer / Supplier Ledger**.
2. Pick the name in **Account**. Their full history is shown: sales, purchases, returns and payments, with a running **Balance**.
    - **Positive** balance: the party owes **you**.
    - **Negative** balance: **you** owe the party.
3. Change the dates to see a period.
4. Use **Print Statement** to give the customer a printed statement, or **Export** to save it as a file.

<div class="shot" markdown>:material-camera: **Screenshot:** the ledger for a customer with balance and Print Statement button. Save as `assets/images/parties/payments-1.png`</div>

## Receive or pay money (Settle Account)

1. In the ledger, pick the customer or supplier and click **Settle Account**.
2. The window lists all **unpaid invoices**. Money owed to you is in **green**, money you owe is in **red**.
3. Enter the **Amount Received** (from a customer) or **Amount Paid** (to a supplier).
4. Choose a **Strategy** and click **Auto-Allocate**. Dukan Khata applies the amount to invoices for you:
    - **Last Credit First**: newest invoices first
    - **First Credit First**: oldest invoices first
    - **Best Fit**: invoices that match the amount best

    Or type the amount yourself in the **Apply** column of each invoice.

5. **Settle via**: **Cash** or **Card**. For card, pick the **Bank Account**.
6. Add a **Reference No.** and **Remarks** if you want, then click **Save**.

<div class="shot" markdown>:material-camera: **Screenshot:** the Settle Account window with an amount auto-allocated across invoices. Save as `assets/images/parties/payments-2.png`</div>

!!! info "Cash payments and the drawer"
    Cash received or paid here is counted in **Settlements (net)** at [day close](../daily-work/day-open-close.md).

## When both sides owe each other

If you have unpaid **sales** to a party and also unpaid **purchases** from them, the window shows **Auto Settle (net receivable against payable)**. Click it first. The two sides cancel each other, and only the difference is left to pay or collect.

## Bank accounts and card machines

Add every bank account and card machine you use, so card payments and bank deposits go to the right place.

1. Go to **Accounts > Bank Accounts** and click **+ Add New**.
2. Fill in **Account Name** (e.g. *Meezan – card machine*), **Bank Name**, **Account No.**, **Branch** and **Method**.
3. Keep **Active** ticked and click **Save**.

<div class="shot" markdown>:material-camera: **Screenshot:** the Bank Account window filled in. Save as `assets/images/parties/payments-3.png`</div>

## Reports

The **Reports** menu has more:

- **Receivables & Payables**: everyone who owes you, and everyone you owe
- **Collections & Payments**: all money received and paid in a period
- **Invoice Settlements**: how each invoice was paid
