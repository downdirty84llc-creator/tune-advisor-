# DD84 weekly revenue and cash review — 2026-12-28

**This review fired on 2026-12-25 at 11:10:54Z and is being written on
2026-12-28.** Run started 10:20:16Z today, read from the clock (T-116).

**It is dated 2026-12-28, not 2026-12-25, because that is when it was written.**

Checkout verified: `HEAD` = `origin/claude/claude-md-docs-cqvhy6` = `ecdd399`,
clean, no `src/`. **162 tracked files against the prompt's 28.**

Week covered: **2026-12-19 to 2026-12-28 — ten days, not seven**, because the
previous review covered 12-12 to 12-18 and this one was delayed.

**Class A. No money was moved.** Nothing charged, refunded, transferred,
subscribed or accepted. Payment systems read only.

---

## 0. What was lost, and what was not backdated

**The session was interrupted for 71 hours, from 2026-12-25T11:11Z to
2026-12-28T10:20Z.** Two runs were in flight:

| Routine              | Fired                | Outcome                                                                     |
| -------------------- | -------------------- | --------------------------------------------------------------------------- |
| Daily command brief  | 2026-12-25T10:50:51Z | **No output. It was cut off before anything was written, and none exists.** |
| **This cash review** | 2026-12-25T11:10:54Z | **Cut off before writing; completed today**                                 |

**No brief was backdated and none will be.** Writing a file called
`2026-12-25-daily-brief.md` today, from connectors read on 2026-12-28, would be
a fabricated record of a day nobody observed. **`docs/ops/briefs/` will show no
daily brief for 2026-12-25, and that gap is the honest entry.**

**This review survives the delay and the daily brief did not**, because a weekly
review's content spans a window while a daily brief is a snapshot of a morning.
**The window is simply ten days instead of seven, and it says so.**

---

> **CORRECTED 2026-12-28T10:30:27Z, after the inbox intake of the same
> morning.** This review was wrong about the week's central fact. **A customer
> paid $300.00 on 2026-12-27 by Zelle**, inside the window below, and this file
> reported the week as closing nothing. The claim is struck through where it
> appears rather than deleted. **The cause is named in §2 and tracked as
> T-425.** See `2026-12-28-inbox-intake.md` §1.

## 1. The week in one line

~~**DD84 closed $0.00 of revenue**, delivered a sixth calibration revision,
bought the consumable for it, and offered a service it cannot quote.~~

**DD84 was paid $300.00, delivered a sixth calibration revision, bought the
consumable for it, offered a service it cannot quote — and still owes the
customer who paid both a reply and $150.00 of work.**

|                                 |                                        |
| ------------------------------- | -------------------------------------- |
| Revenue closed, 12-19 to 12-28  | ~~**$0.00**~~ → **$300.00** (12-27)    |
| Calibration revisions delivered | **1** (revision #6, 2026-12-22)        |
| Invoices raised                 | **0**                                  |
| Quotes issued                   | **0**                                  |
| New priced offers made          | **1 — with no price attached** (T-411) |
| Deposits received               | **None readable**                      |

---

## 2. Revenue closed — and the defect that got it wrong

**Revenue closed this window: $300.00**, received 2026-12-27T22:14:42Z by Zelle,
memo "Tune owe 150 for final tune" (thread `1a2b992012644a7c`).

**Storefront, read live this run:** `ordersCount` is **EXACT = 1** for the
store's lifetime. Order **#1001**, 2026-10-23T11:56:43Z, **$550.00**, `PAID`,
`FULFILLED`. **No order has been placed in 66 days** — which remains true, and
was never the same statement as "no revenue".

**`productsCount` is EXACT = 108** — unchanged since 2026-12-22, **a third
consecutive hold.** The 12-23 brief corrected the implied growth slope; **three
readings now confirm that correction.**

### What went wrong, stated plainly

~~**Nothing else is readable.** Stripe, PayPal, Shopify Balance and the bank
could not be reached. **No revenue total here spans them and none is
estimated.**~~

**Every clause of that was true and the conclusion drawn from it was still
wrong.** Stripe, PayPal, Shopify Balance and the bank genuinely have no
connector. **But the bank's own alert mail is in the mailbox this platform reads
every weekday, and it names the payment, the date and the amount.** The review
treated "no payment-system connector" as "no way to see money arriving", and
there was a way.

**So the rule it was obeying needs sharpening.** "A connector that cannot be
reached makes that section not available this run, never an estimate" is sound.
**It does not license reporting $0.00** — $0.00 is not "not available", it is a
figure, and it was the wrong one. **Where a system is unreachable but its
notifications are not, the notifications are evidence and must be read.**

**This is not a one-week slip.** The 12-18 review reported `$0.00` for a window
containing **$1,250.00** of the same kind of receipt. **December's Zelle
receipts total $2,970.00** — against a registry all-time revenue figure of
$3,507.86 that is 147 days stale.

**T-425 (Critical)** carries the fix: the revenue line must be sourced from the
bank alerts as well as the storefront, and the long-running "unattributed
inflows" total (T-88, T-92, T-113, T-315) must be reconciled against it. **Until
that is done, every revenue figure this record has published understates the
business.**

---

## 3. The baseline, and what can still be verified

| Registry figure             | Value                                   | Verified   | Age today                     |
| --------------------------- | --------------------------------------- | ---------- | ----------------------------- |
| All-time revenue            | **$3,507.86**                           | 2026-08-03 | **147 days**                  |
| Paid invoices               | 10                                      | 2026-08-03 | 147 days                      |
| Distinct customers          | 3                                       | 2026-08-03 | 147 days                      |
| Concentration               | 67% one customer; 99% two               | 2026-08-03 | 147 days                      |
| Payments since the baseline | +$2,100.00 charged, +$2,080.31 received | 2026-10-30 | **59 days**                   |
| Shopify orders, all time    | 1 — #1001                               | 2026-10-29 | **re-verified live this run** |

**Re-verification was attempted on all six and succeeded on one, exactly as on
2026-12-18.** The other five rest on systems this session cannot reach, **so
they are quoted at the registry's dates and not as current fact.**

**Change against the baseline this week: none.** No figure moved.

**$499.18 retained on order #1001 is still the only revenue figure traced end to
end — now 66 days old, and nothing has been added to the traced column since.**

---

## 4. Costs committed this week

| Date           | Cost                                             | Amount                                                                                      | Rail                   |
| -------------- | ------------------------------------------------ | ------------------------------------------------------------------------------------------- | ---------------------- |
| **2026-12-21** | Store platform and apps                          | **$78.00** ($39 + $39)                                                                      | **PayPal**             |
| 2026-12-21     | **Tuning credits** — the per-vehicle consumable  | **Not read.** The order confirmation was read for its existence, not its total              | Not established        |
| 2026-12-21     | A performance-parts order, confirmed and shipped | **Not established** — the business card was declined and the order completed anyway (T-405) | Not established        |
| 2026-12-24     | Two declines, same merchant, 7 seconds apart     | **Withheld, A-19**                                                                          | Two cards, both locked |

**The tuning-credit total is "not read", not "withheld".** **The distinction
matters and this review will not blur it:** A-19 withholds figures this record
has seen; **this one it never looked at.** Reading it needs one message body,
and **it belongs in the next intake, not in an estimate here.** T-424.

**Recurring costs now known:** $78.00/month for the store (T-394), **a business
seat on the agent platform whose price is still not in the record** (T-419), and
the front-door platform — **which ends today**, §6.

---

## 5. Receivables, and the defect behind the empty ageing

**Invoiced receivables: $0.00. Receivables ageing is empty — and that is still
the defect, not a clean result.**

| Priced work                                       | Amount                         | Invoiced? | Task         |
| ------------------------------------------------- | ------------------------------ | --------- | ------------ |
| Accumulated priced work                           | **$699.00**                    | **No**    | T-185        |
| T-64 — second tuning job, 7th revision 10-29      | **$350.00**                    | **No**    | T-221        |
| **Subtotal, priced and never invoiced**           | **$1,049.00**                  |           |              |
| 2026-12-13 delivery                               | **No price exists**            | No        | T-350        |
| 2026-12-17/18/22 — **six revisions, one vehicle** | **No price exists**            | No        | T-393, T-412 |
| **Transmission tuning, offered 12-22**            | **Offer made, no rung quoted** | No        | **T-411**    |

**$1,049.00 is invisible rather than overdue.** **The December work has no price
to be invisible about** — and this week it acquired a cost (§4) and an onward
offer (T-411) while still having none.

**Largest overdue receivable: $350.00 on T-64 (T-221)** — still the largest the
record can name, **and still only because it is the largest with a number
attached.**

---

## 6. Upcoming spend, and the one that lands today

| Date                   | Commitment                                                    | Amount                                    | Status                      |
| ---------------------- | ------------------------------------------------------------- | ----------------------------------------- | --------------------------- |
| **2026-12-28 — today** | **The front door's platform subscription ends**               | Not stated                                | **A-37 pending throughout** |
| 2027-01-01             | A supplier's marketing claims an LS/LT price rise             | **A vendor claim, not a price notice**    | Unverified                  |
| **2027-01-04**         | A-39's fulfilment subscription, next charge                   | Withheld, A-19                            | **Pending decision**        |
| **2027-01-04**         | Advertising bid caps convert to targets that are **not caps** | Unknown — the account has never been read | T-384                       |
| 2027-01-18             | Listing shows the business open on a public holiday           | —                                         | T-421                       |

**The front door ends today and A-37 has been pending since before the date was
known.** **The 12-24 brief established there was no working day between then and
now. There is now none left at all.**

**Still true from T-385 and demonstrated twice since:** turning a card off does
not stop a recurring charge. **On 12-21 a charge went through on PayPal; on
12-24 two cards were refused on one attempt.** **The card is not the control.**

---

## 7. Margin

**Not computable, and not estimated.**

**Six revisions have been delivered to one vehicle with no price recorded.** A
cost now exists behind them — the tuning credits — **and its total has not been
read.** **So neither side of the margin is in hand**, and the 12-18 review's
position is unchanged except that the cost side moved from absent to unread.

**Order #1001 remains the only traced line**: $550.00 charged, $530.31 paid out,
$31.13 Georgia and county sales tax, **$499.18 retained.** **A
payment-processing margin, not a job margin** — the cost of fulfilling it is
still not recorded.

---

## 8. Corrective actions

| #   | Finding                                              | Action implied            | Task                | Owner?         |
| --- | ---------------------------------------------------- | ------------------------- | ------------------- | -------------- |
| 1   | **The front door ends today**                        | **Decide A-37**           | A-37, T-395         | **Yes**        |
| 2   | An offer was made that cannot be quoted              | Set the transmission rung | **T-411**, A-21     | **Yes — A-21** |
| 3   | Six revisions, no price, now with a cost behind them | Price and invoice         | T-393, T-412, T-406 | **Yes — A-21** |
| 4   | $1,049 priced and never invoiced                     | Raise the two invoices    | T-185, T-221        | **Yes**        |
| 5   | A tuning-credit total was never read                 | Read one message body     | **T-424**           | No — agent     |
| 6   | A-39 charges 2027-01-04; card-off is no control      | Decide on its merits      | A-39, T-385         | **Yes**        |

---

## 9. Cash position, largest receivable, decision needed

**Cash position: both withheld and unread, and this part stands.** A-19
withholds the figure; **no bank or card connector exists in this session, so no
balance was available to withhold.** An alert names a transaction, not a
balance, so the correction in §2 does not reach this line.

**The shape, from alert mail across the window:** a business debit card off
since 2026-12-21, **six declines**, and a monthly statement whose figure was not
read. ~~a second card locked, two declines on one purchase attempt~~ — **the
second card is a consumer card being switched on and off by hand, five times in
four days, not a locked one** (intake §4, T-431).

> **The sharpest version of §2's defect sits in this very paragraph.** It says
> "the shape, from alert mail across the window" — **so the review did read the
> bank's alert mail. It read it for card status and not for deposits.** The
> $300.00 notice was in the same sender's mail, in the same window, four
> messages away. **This was not a missing connector. It was reading the right
> inbox for the wrong thing.**

**Largest overdue receivable: $350.00 on T-64.**

**The decision the owner needs, and it is today's:**

1. **A-37 — the front door's platform ends today.** There is no working day left
   before it.
2. **A-21 — price the December work and the transmission offer.** A customer was
   invited to telephone about a service nobody is authorised to quote, six days
   ago.
3. **A-39, before 2027-01-04** — on its merits, since the card being off does
   not stop it.

~~**The week in summary: nothing came in**, three costs went out, a seventh
calibration-related obligation was created, and the one dated decision on the
board arrived at its deadline undecided.~~

**Corrected:** **$300.00 came in on 12-27 and this review did not see it.**
Three costs went out, a seventh calibration-related obligation was created, the
one dated decision on the board arrived at its deadline undecided — **and the
customer who paid is owed a reply and $150.00 of work that nobody is authorised
to price.**
