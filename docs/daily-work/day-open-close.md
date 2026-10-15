# Day open & close

Dukan Khata works in **business days**. You must **open the day** before you can sell. At night you **close the day**: count the cash, check the card total, and see whether anything is short.

!!! info "Why this matters"
    Day close tells you the exact cash that *should* be in the drawer: opening cash + cash sales − cash purchases ± cash in / out − expenses. If the counted cash is different, you know the same night, not at the end of the month.

## Where to find it

| You are on | Open the day | Close the day |
|---|---|---|
| **Sale screen** (cashier) | **More Options > [F9] Day Open**, or press ++f9++ | **More Options > [F9] Day Close**, or press ++f9++ |
| **Main menu** (admin) | **Accounts > Cash Management > Open Day** | **Accounts > Cash Management > Close Day** |

## Open the day

1. Press ++f9++ on the sale screen, or click **Open Day** in Cash Management.
2. Check the **Business Date**.
3. Count the cash in the drawer and type it in **Counted Cash**.
    - The window shows how much was kept in the drawer at the last close.
    - If your count is different, Dukan Khata records the difference as *short* or *over*.
    - On your very first day, enter the cash you are starting with.
4. Click **Open Day**.

<div class="shot" markdown>:material-camera: **Screenshot:** the Day Open window with Counted Cash filled in. Save as `assets/images/daily-work/day-open-1.png`</div>

!!! warning "The previous day must be closed first"
    If yesterday is still open, Dukan Khata asks you to **close it first**, then opens the new day.

## Close the day

Before closing:

- Finish or delete any **stashed** (held) sales (++f1++ with an empty cart). The day will not close while there are stashed sales. See [Make a sale](sale.md#stash-a-sale-and-bring-it-back).
- Print or note the **card machine settlement total** for today.

Then:

1. Press ++f9++ on the sale screen (with an empty cart), or click **Close Day** in Cash Management.
2. Read the summary at the top:

    | Line | Meaning |
    |---|---|
    | Opening Float | Cash in the drawer when the day opened |
    | Cash Sales | Cash taken from sales (minus cash refunds) |
    | Settlements (net) | Cash received from / paid to customers and suppliers |
    | Cash Purchases | Cash paid for stock |
    | Cash In / Cash Out | Cash added or removed during the day, including expenses |
    | **Expected Cash** | What should be in the drawer now |
    | **Expected Card** | Card sales + card collections today |

3. Count the drawer and enter **Counted Cash**. It shows **Balanced**, **Short** or **Over** straight away.
4. Enter the **Card (machine)** total from your card machine report.
5. **Keep in Drawer**: how much cash you leave for tomorrow (change money). The rest is taken out.
6. **Deposit To**: if you are taking the extra cash to the bank, pick the bank account. Otherwise leave it as *(Not deposited to bank)*.
7. Add **Remarks** if anything was short or over.
8. Keep **Print day-end report** ticked and click **Close Day**, then confirm.

<div class="shot" markdown>:material-camera: **Screenshot:** the Day Close window with summary, counted cash and the Short/Over label visible. Save as `assets/images/daily-work/day-close-1.png`</div>

<div class="shot" markdown>:material-camera: **Screenshot:** the printed day-end report. Save as `assets/images/daily-work/day-close-2.png`</div>

!!! danger "Day close cannot be undone"
    Check your counts before you confirm. After closing, you can still view and reprint the day in **Accounts > Cash Management**.

After closing, Dukan Khata runs the **backup** (if it is switched on) and asks whether to **open the next day** now.

## Closing time

Your shop has a **cutoff time**, for example 4:00 am for a shop that closes after midnight.

- Sales before the cutoff count for the previous business day.
- After the cutoff, an unclosed day becomes **overdue**. The sale screen shows the date with *(overdue)*, and you must **close it before you can sell again**.
- You cannot close a day before it has started. For example, today's day cannot be closed at 2 am if the cutoff is 4 am.

## Cash In / Cash Out

Use this when cash goes into or out of the drawer **without a sale**: adding change money, the owner taking cash, or depositing to the bank.

1. On the sale screen press ++f7++ (or **More Options > [F7] Cash In / Out**). In the main menu, use **Accounts > Cash Management > Cash In / Out**.
2. Choose:
    - **Cash In**: money put into the drawer
    - **Cash Out**: money taken out of the drawer
    - **Expense**: shop expense paid from the drawer (see [Expenses](expense.md))
3. Enter the **Amount** and a **Reason**. For Cash In / Out you can pick a **Bank**, if the money came from or went to the bank.
4. Click **Save**. Today's movements are listed below.

<div class="shot" markdown>:material-camera: **Screenshot:** the Cash In / Out window. Save as `assets/images/daily-work/cash-in-out-1.png`</div>

!!! tip "Not enough cash for a purchase?"
    If you pay a supplier in cash and the drawer does not have enough, Dukan Khata offers to record the shortfall as **Cash In from owner**. The drawer total then stays correct.

## Past days

**Accounts > Cash Management** lists past business days. Pick a **From** / **To** date and click **Load**. Select a day and click **Print Report** to reprint its day-end report.

<div class="shot" markdown>:material-camera: **Screenshot:** the Cash Management screen with a list of days. Save as `assets/images/daily-work/cash-management-1.png`</div>
