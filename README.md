# AI CFO — demo

**Author:** Denis Gazizov

AI-native finance tools for small and mid-sized businesses, built with **Grok agents**.

This repository holds an **anonymized, static demo** of finance tools built with Grok agents. The first two run in production for a multi-venue
sports academy in the UAE; the third is a new example with entirely invented data:

1. **Interactive Cash Flow Budget (CFB)** — `demo/cfb.html`
2. **Driver-based Financial Model** — `demo/fm.html`
3. **Amazon profit dashboard** — `demo/amazon.html` (**[live demo](https://demo-cfo.82-148-248-178.sslip.io/amazon.html)**)

> All company names, venues, people, banks and amounts in this repo are **fictitious**
> ("Northstar Gymnastics Academy"). The demo is a copy of the real dashboards with names replaced,
> text translated to English and every money amount scaled by one constant factor. Formulas, model structure and
> logic are unchanged, so all totals still reconcile.

Open `demo/index.html` in a browser (or start from the [live demo](https://demo-cfo.82-148-248-178.sslip.io/)). No build step, no server and no external resources are needed.

## Screenshots

| Cash Flow Budget — dashboard | Liquidity forecast + payment calendar |
|---|---|
| ![CFB dashboard](https://demo-cfo.82-148-248-178.sslip.io/screenshots/cfb_dashboard.png) | ![Liquidity and payment calendar](https://demo-cfo.82-148-248-178.sslip.io/screenshots/cfb_liquidity_paycal.png) |

| Financial Model — drivers and scenarios | Financial Model — monthly P&L |
|---|---|
| ![Financial model](https://demo-cfo.82-148-248-178.sslip.io/screenshots/fm_dashboard.png) | ![P&L](https://demo-cfo.82-148-248-178.sslip.io/screenshots/fm_pnl.png) |

More: [cash flow statement](https://demo-cfo.82-148-248-178.sslip.io/screenshots/cfb_cashflow_statement.png), [transaction log](https://demo-cfo.82-148-248-178.sslip.io/screenshots/cfb_transactions.png), [class occupancy](https://demo-cfo.82-148-248-178.sslip.io/screenshots/cfb_occupancy.png). The PNG files are served from the live demo (the GitHub repo stores the HTML and docs; screenshots are linked from there).

## 1. Interactive Cash Flow Budget (CFB)

- **Daily liquidity forecast** against a cash reserve: first day below the reserve, first negative balance, liquidity floor.
- **Weekly plan vs actual** with a rolling plan (each day uses the latest plan version known before that day).
- **Cash flow statement** by category and line item for any period (days, weeks, months, quarters, years), with drill-down to transactions.
- **Transaction log** imported from bank statements and card acquirers.
- **Payment calendar**: drag an open planned payment to another payment day (Fridays, payroll/WPS day, cheque days) and the balance and liquidity floor are recalculated instantly. Paid items and sent payment orders are locked. In production a **Confirm** button sends the move to a small server queue, and an agent writes it back to the Cash Flow Budget sheet after reconciliation. The demo runs in preview mode.
- **Class occupancy** from the booking system (no personal data) to link capacity with revenue.

## 2. Financial Model

- Revenue chain: seats by level × retention and growth × price − unserved overflow → venue revenue.
- Capacity: extra hall hours, new groups, and a new-school trigger when overflow reaches break-even.
- Cost drivers: coach hours, rent, admin steps, acquisition marketing (CAC), cost-reduction packages.
- Cash separately from P&L: term prepayments, rent paid in advance, payroll paid the following month, quarterly VAT, corporate tax (UAE CIT 9% above AED 375,000).
- A reverse calculation finds how many students are needed for a target EBITDA or owner dividend.
- A detailed monthly P&L tab that reconciles to the model workbook.

## 3. Amazon profit dashboard

[Open the live demo](https://demo-cfo.82-148-248-178.sslip.io/amazon.html) · file: `demo/amazon.html`

![Amazon profit dashboard](https://demo-cfo.82-148-248-178.sslip.io/screenshots/amazon_dashboard.png)

A self-contained page for a **fictitious** UAE home-and-kitchen brand ("Northstar Home") on Amazon.ae and Amazon.sa. It follows the layout and
calculations of a seller profit dashboard that Grok agents refresh daily from Amazon order and payout data, but **every number, SKU and ASIN here is invented**.
Amazon.ae (AED) and Amazon.sa (SAR) are separate tabs and are never mixed. Profit is shown **before cost of goods**, as in production, where the
SKU-to-product cost mapping is still to be filled in.

- **KPI tiles** for the chosen period (today, yesterday, 7 days, month to date, last month): net sales, refunds, Amazon fees (referral, FBA, other), discounts, gross profit and margin, ads from payouts and net payout.
- **Metrics by period:** a 17-row table with all five periods side by side. Fees for orders without a payout yet are estimated at SKU averages and shown separately. Values from closed payouts (ads, service fees, adjustments, net payout) are marked `*` when a period is only partly covered and `n/a` when its payouts are not closed.
- **Daily trend:** sales and gross profit for every day since 1 November. Refunds and returned fees are counted on the refund date.
- **Products (SKU):** profit per SKU for last month or the last 7 days, with search, sorting and "show all". The total row reconciles to the period table.
- **Payouts:** settlement groups with status, transfer result, period, amount and event count. The page checks that the closed groups add up to the net payout.
- **How it is calculated:** sales minus refunds minus Amazon fees is gross profit; ads, service fees and adjustments come from closed payouts only.

The data is generated once and embedded in the page, so every total is summed from the same line-level orders, refunds and fees and the figures reconcile.

## How the Grok agents work

The dashboards are the visible layer. Behind them, Grok agents do the routine finance work:

1. **Import bank statements.** Agents read statements from several banks and card acquirers (PDF, CSV, XLSX), normalise
   them into one transaction register, deduplicate them and classify every line to a cash flow line item.
2. **Match actuals to plan.** Each payment and receipt is matched to the planned line in the Cash Flow Budget
   (payment register, contracts, invoices, sales plan). Matched lines become actuals. Unmatched or partial lines are flagged
   for reconciliation, and overdue planned items are rolled forward.
3. **Flag shortfalls.** After every import the daily balance is recomputed. The agent reports the first day below the
   reserve, the first negative balance and the liquidity floor, and proposes which payments to move. The CFO confirms in the
   payment calendar.
4. **Explain variances.** Weekly plan-vs-actual variances are explained in plain language and posted to the CFO.
5. **Rebuild and publish.** Agents rebuild the static dashboard from the sheets and publish it.

Rules the agents follow: read-only access to source systems unless the CFO asks for a write; every correction is agreed with
the CFO first; no personal data or individual salaries in dashboards; each change is logged with a backup.

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Roadmap

1. **Cash Flow Budget** — live 12-month plan connected to bank statements and the CRM *(this demo)*.
2. **Payments register** — weekly list of upcoming payments with approval status, priority and a check against available
   cash from the Cash Flow Budget.
3. **Reporting stack** — P&L from accruals, plan-vs-actual reports, bank statement import for several banks, and
   intercompany reconciliation between related companies.
4. **Self-updating financial model** — builds the annual plan, tracks it through the year and automatically recalculates
   and rebuilds the forecast as P&L actuals come in *(this demo shows the model layer)*.

## Live demo

The live demo is public, with fictitious names and amounts: [https://demo-cfo.82-148-248-178.sslip.io/](https://demo-cfo.82-148-248-178.sslip.io/).

## License

[MIT](LICENSE)
