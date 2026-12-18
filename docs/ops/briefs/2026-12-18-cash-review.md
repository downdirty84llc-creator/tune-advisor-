# DD84 weekly revenue and cash review — 2026-12-18

Routine fired 11:10:49Z. Run started 11:11:05Z, read from the clock (T-116).

Checkout verified: `HEAD` = `origin/claude/claude-md-docs-cqvhy6` = `2737d38`,
clean, no `src/`. **150 tracked files against the prompt's 28.**

Week under review: **2026-12-12 to 2026-12-18.**

**Class A. No money was moved.** Nothing charged, refunded, transferred,
subscribed or accepted. Payment systems were read only.

Today's intake (OL-0163) and daily brief (OL-0164) are cited, not repeated.

---

## 1. The week in one line

**DD84 delivered calibration work to two different customers this week and
closed $0.00 of revenue.**

|                                |                                   |
| ------------------------------ | --------------------------------- |
| Revenue closed, 12-12 to 12-18 | **$0.00**                         |
| Jobs delivered, 12-12 to 12-18 | **2** (2026-12-13 and 2026-12-17) |
| Invoices raised                | **0**                             |
| Quotes issued                  | **0**                             |
| Deposits received              | **None readable** — see §6        |

**Previous reviews have reported a stalled pipeline. This one reports completed
delivery with no revenue event attached to it**, which is a different and worse
condition: a stalled quote has not consumed anything yet, and **delivered work
has already spent the owner's hours.**

---

## 2. Revenue closed

**Storefront, read live this run:** `ordersCount` is **EXACT = 1** for the
store's lifetime — order **#1001**, 2026-10-23T11:56:43Z, `PAID`, `FULFILLED`,
**$0.00 refunded**. **Seventh consecutive identical reading.**

**No order has been placed in 56 days.**

**Nothing else is readable.** Stripe, PayPal, Shopify Balance and the bank could
not be reached this run (§6). **No revenue total in this review spans them, and
none is estimated.**

---

## 3. The baseline, and what can still be verified against it

`ventures.md` holds the verified DD84 figures. **The routine's own prompt says
the August baseline is stale by the 30-day rule, and it is — but so is the line
beneath it.**

| Registry figure             | Value                                   | Verified   | Age today                                      |
| --------------------------- | --------------------------------------- | ---------- | ---------------------------------------------- |
| All-time revenue            | **$3,507.86**                           | 2026-08-03 | **137 days**                                   |
| Paid invoices               | 10                                      | 2026-08-03 | **137 days**                                   |
| Distinct customers          | 3                                       | 2026-08-03 | **137 days**                                   |
| Concentration               | 67% one customer; 99% two               | 2026-08-03 | **137 days**                                   |
| Payments since the baseline | +$2,100.00 charged, +$2,080.31 received | 2026-10-30 | **49 days**                                    |
| Shopify orders, all time    | 1 — #1001                               | 2026-10-29 | **50 days**, but **re-verified live this run** |

**Re-verification was attempted on every line and succeeded on exactly one.**
The storefront line is confirmed. **The other five rest on a system this session
cannot reach**, so they are quoted as the registry's figures at the registry's
dates, **not as current fact.**

**Change against the baseline this week: none.** No figure in the table above
moved between 12-12 and 12-18.

**$499.18 retained on order #1001 remains the only revenue figure in this
registry traced end to end** — charged, fee, tax and payout. **That was true on
2026-10-29 and it is still true 50 days later**, which is itself the finding:
**nothing has been added to the traced column since.**

---

## 4. Two unattributed-inflow figures, and no stated relationship

**This record now carries two different unattributed-inflow totals for two
different windows, and nothing says how they relate.**

| Figure                                        | Window                  | Source                        | Verified   |
| --------------------------------------------- | ----------------------- | ----------------------------- | ---------- |
| **$1,550.00 of $2,100.00** attached to no job | 2026-10-22 → 2026-10-29 | `ventures.md`                 | 2026-10-30 |
| **$2,200.00** attached to no job              | since 2026-11-30        | 2026-12-11 cash review, T-348 | 2026-12-11 |

**These are not the same quantity and neither supersedes the other.** The first
covers October; the second begins 2026-11-30, a month later. **A reader could
add them to $3,750 or assume the later replaced the earlier. Both readings are
wrong, and the record does not currently say so.** This review says it. T-389.

**The $2,200 figure itself contains a correction worth keeping visible:** it was
reported as $2,000 until 2026-12-11, when the $200.00 cheque deposited 12-06 and
credited 12-07 was read for the first time.

---

## 5. Receivables, ageing, and the thing that is actually wrong

**Invoiced receivables: $0.00. Receivables ageing is therefore empty.**

**That is not a clean result — it is the defect.** Nothing can age because
nothing was invoiced.

| Priced work                                         | Amount              | Invoiced? | Task         |
| --------------------------------------------------- | ------------------- | --------- | ------------ |
| T-185's accumulated priced work                     | **$699.00**         | **No**    | T-185        |
| T-64 — a second tuning job, 7th revision sent 10-29 | **$350.00**         | **No**    | T-221        |
| **Subtotal, priced and never invoiced**             | **$1,049.00**       |           |              |
| 2026-12-13 delivery                                 | **No price exists** | No        | T-350        |
| 2026-12-17 delivery, two revisions                  | **No price exists** | No        | T-381, T-383 |

**$1,049.00 is invisible rather than overdue**, and the two December deliveries
are not even that — **they have no price to be invisible about.**

**T-221 names the $350 on T-64 as the largest overdue receivable. It is the
largest one the record can name, because it is the largest one with a number
attached.** The two December jobs could each exceed it and nobody can say,
**which is the point.**

### What is at stake, labelled as conditional

`ventures.md` carries a Core rung for **GM custom ECU tuning at $350 / $450 /
$650**, verified 2026-10-29. **If — and only if — both December jobs were priced
on that rung, they would be worth $700 to $1,300 between them**, which against
$5,588.17 of derived all-time receipts is **12.5% to 23.3%**.

**That range stays a range.** No midpoint is given and none should be read in.
**And it rests on an assumption this record cannot make:** which rung applies is
Class E, **and one of the two vehicles is not a GM at all**, so the GM rung may
not reach it. **The figure is offered to show the order of magnitude of what is
not being billed, not as a receivable.**

---

## 6. Systems not available this run

| System          | State                                               | Consequence                                           |
| --------------- | --------------------------------------------------- | ----------------------------------------------------- |
| Stripe          | No MCP server in this session                       | Invoices, charges and payouts unreadable              |
| PayPal          | Authorisation required; sign-in refused since 12-11 | PayPal invoices unreadable                            |
| Shopify Balance | Token lacks `read_shopify_payments` (T-346)         | Payout timing unreadable                              |
| Bank            | No connector                                        | Balance and cleared items visible only via alert mail |
| Card issuer     | No connector                                        | Statement balance unreadable                          |

**Four of the five payment surfaces this business uses cannot be read from
here.** The storefront is the exception, and it reports one order.

**Unknown is not zero.** The $0.00 in §1 is the _storefront's_ closed revenue
for the week, confirmed live — **not a claim that no money moved anywhere.**

---

## 7. Expenses and upcoming spend

| Date           | Commitment                                                            | Amount                                                                                         | Status                 |
| -------------- | --------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------- |
| **2026-12-21** | A card issuer's AutoPay, **set to the full statement balance**        | **Not stated in the notice** — the figure is the statement balance, which lives in the account | Committed; **3 days**  |
| 2026-12-28     | The front door switches off (A-37)                                    | —                                                                                              | Decision pending       |
| **2027-01-01** | A supplier's marketing claims an LS/LT price rise                     | Not read in full; **a vendor marketing claim, not a supplier price notice**                    | Unverified             |
| **2027-01-04** | A-39's monthly fulfilment subscription, next charge                   | Withheld, A-19                                                                                 | **Pending decision**   |
| **2027-01-04** | Advertising bid caps convert to targets that are **not caps** (T-384) | Unknown — the account has never been read                                                      | Exposure, not a charge |

**Two automatic financial events land on 2027-01-04**, and the AutoPay three
days from now takes a full statement balance rather than a minimum.

**The bank has removed one control the owner may have believed was in place.**
Its notice (T-385) states that recurring payments may still be approved while a
card is off, and that turning a card off will not stop transactions presented as
recurring. **The business debit card has been off since 2026-12-14. That does
not stop A-39's subscription.**

---

## 8. Margin

**Not computable, and not estimated.**

Job-level margin needs a price and a delivery cost. **The two jobs delivered
this week have neither recorded**: no price exists, and the delivery cost is the
owner's own unbilled hours, which this record does not track.

**Order #1001 is the only job in the record with a traced margin line** —
$550.00 charged, $530.31 paid out, $31.13 of that sales tax collected for
Georgia and a county, **$499.18 retained.** That is a payment-processing margin,
not a job margin: **the cost of fulfilling it is not recorded either.**

---

## 9. Corrective actions

| #   | Finding                                                  | Action implied                                  | Task                | Owner?         |
| --- | -------------------------------------------------------- | ----------------------------------------------- | ------------------- | -------------- |
| 1   | Two jobs delivered this week, $0.00 charged              | **Price both, then invoice**                    | T-383, T-350, T-381 | **Yes — A-21** |
| 2   | A responsive customer is waiting on a half-delivered job | Open the datalog; finish the revision           | T-382               | **Yes**        |
| 3   | $1,049 priced and never invoiced                         | Raise the two invoices                          | T-185, T-221        | **Yes**        |
| 4   | Two unattributed-inflow totals, no stated relationship   | State the relationship in `ventures.md`         | **T-389**           | No — agent     |
| 5   | Five of six registry revenue lines cannot be re-verified | Record which are unverifiable, not merely stale | **T-390**           | No — agent     |
| 6   | AutoPay takes a full statement balance in 3 days         | Confirm the account can carry it                | T-386               | **Yes**        |
| 7   | Card-off is not a control over recurring charges         | Decide A-39 on its merits                       | T-385, A-39         | **Yes**        |

---

## 10. Cash position, largest receivable, decision needed

**Cash position: withheld under A-19, and the figure was not read this run
either.** No bank or card connector exists in this session, so **the balance was
not available to withhold** — the honest statement is that it is both withheld
by policy and unread in fact. **The shape, from alert mail over recent weeks: a
business debit card deliberately switched off since 2026-12-14 and still off,
and a full statement balance due to be withdrawn on 2026-12-21.**

**Largest overdue receivable: $350.00 on T-64 (T-221)** — the largest the record
can name, and named only because it has a number. **Two jobs delivered in the
last five days may each be larger, and neither has been priced.**

**Decision needed from the owner:**

1. **Price the December work (A-21).** Two customers, five days, $0.00 charged.
   A-21 now gates nineteen rows and this is what it gates.
2. **A-39, on its merits, before 2027-01-04** — the card being off is not the
   answer, per §7.
3. **The AutoPay on 2026-12-21** lands in three days at full statement balance.

**This was not a quiet week for the shop and it was a silent one for the
accounts.** Work went out twice; nothing came in; nothing was billed.
