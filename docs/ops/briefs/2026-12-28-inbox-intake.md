# DD84 inbox and lead intake — 2026-12-28

Run started 2026-12-28T10:20:16Z, fired 10:20:29Z. Both read from the clock
(T-116). Window: **2026-12-25T10:20Z → 2026-12-28T10:25Z** — three days,
covering Christmas Day, the weekend and this morning.

Checkout: `HEAD` = `origin/claude/claude-md-docs-cqvhy6` = `ae0eeb1`, clean, no
`src/`. **163 tracked files against the prompt's 28.**

**Class A, drafting only. Nothing was sent, forwarded or replied to. No label
was applied and no mail state was changed. No link in any message was followed
and no attachment was downloaded.**

**New leads: 0. New tasks: 6. Corrections to this record: 2, one of them to a
file committed 58 minutes ago.**

---

## 1. The finding that contradicts this morning's cash review

**A customer paid DD84 $300.00 on 2026-12-27 at 22:14:42Z, by Zelle, with the
memo "Tune owe 150 for final tune".** Thread `1a2b992012644a7c`.

**The cash review committed at 10:24Z today says "Revenue closed, 12-19 to
12-28: $0.00" and headlines the week as "DD84 closed $0.00 of revenue".** That
window contains this payment. **The figure is wrong and has been corrected in
place** — §6.

**It is worse than one missed payment.** Searching the mailbox for the whole
channel returns this, newest first:

| Date               | Amount        | Memo as supplied              | Thread             |
| ------------------ | ------------- | ----------------------------- | ------------------ |
| 2026-12-27         | **$300.00**   | "Tune owe 150 for final tune" | `1a2b992012644a7c` |
| 2026-12-18         | **$1,000.00** | none                          | `1a2893da40cf6d12` |
| 2026-12-13         | **$250.00**   | "mecanic Labor"               | `1a27019f07aba4fc` |
| 2026-12-09         | **$500.00**   | none                          | `1a25d28d3ef65adc` |
| 2026-12-07         | **$20.00**    | "Gas"                         | `1a252318bf08e2db` |
| 2026-12-02         | **$550.00**   | "Tune"                        | `1a238f8fdecca3fe` |
| 2026-12-02         | **$350.00**   | "Tune"                        | `1a238f8fdecca3fe` |
| **December total** | **$2,970.00** |                               |                    |

**Against a registry all-time revenue figure of $3,507.86, verified 2026-08-03
and 147 days stale, December's receipts on this one rail come to 85% of it.**

**The $20.00 "Gas" is not characterised here as business revenue.** The rest
carry tuning and labour memos or no memo at all. **Which of them is DD84 revenue
and which is not is the owner's call, not this run's** — that is exactly what
T-88, T-92 and T-113 have been asking since October.

### This is not a channel the record had never seen

**It would be easy, and wrong, to call this a discovery.** This record has
tracked Zelle since October: T-88 ($450, "tune"), T-92 ($700, "mecanic tune"),
T-113 ($400, "Tune"), T-315 (a cheque), and a running "unattributed inflows"
total that reached **$2,200** on 12-14. **The rail is well documented.**

**What is broken is the join.** The cash review's "Revenue closed" line is
sourced from Shopify alone, so it reports **$0.00** while the same repository,
in the same week, carries a four-figure unattributed-inflow total. **Two numbers
in one record, about the same money, that have never been reconciled.** The
12-18 review said `$0.00` with $1,250 of Zelle inside its window. The 12-28
review said `$0.00` with $300 inside its window.

**The defect is structural and it is mine: a routine that reads four payment
systems, finds all four unreachable, and reports $0.00 instead of reading the
bank's own alert mail that is sitting in the inbox it scans every weekday.**
T-425, Critical.

---

## 2. Costs that were not in any record

**The HP Tuners order of 2026-12-27T20:24Z** — 2 Universal Credits, **$99.98**,
tax $0.00, paid by card. Threads `1a2b92ccf29c15a9` (received) and
`1a2b92ccd5b0d736` (complete).

**This gives the consumable a unit price for the first time: $49.99 per
credit.** It **partly answers T-424** — but only for the 12-27 purchase. **The
12-21 purchase total is still unread**, and these are two separate orders, so
the figure cannot be carried across.

**A monthly software subscription nobody has recorded.** PayPal receipt
2026-12-27T10:44Z, thread `1a2b71a6bf71a413`: **$10.89 per month** for a
"Standard Version" licence from an overseas software vendor, **billing monthly
since 2026-02-27, for 59 cycles**, next charge **2027-01-27**. **Outstanding two
cycles are in arrears, at $21.78.**

**59 cycles at $10.89 is a $642.51 commitment running to about January 2031**,
roughly eleven cycles in. **It does not appear in any register row, any cash
review or `ventures.md`.** T-426.

**So the recurring-cost picture is now:** $78.00/month store (T-394),
**$10.89/month software (new)**, the agent-platform seat at an unrecorded price
(T-419), and the front door whose subscription **ends today** (A-37).

---

## 3. Two more sales channels closed in the window

| Date                 | Channel                            | What the notice says                               | Reason stated?                                                                                                                               |
| -------------------- | ---------------------------------- | -------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| 2026-12-26T05:02:57Z | **A short-video marketplace**      | Seller application **not approved**                | **No.** The mail says "review the reason below" and then gives none — only resubmit, appeal, a manual-review intake form and a support group |
| 2026-12-26T08:38:41Z | **An image-discovery marketplace** | **Verified merchant status temporarily suspended** | **No.** The body is link-only; the reason is behind a console sign-in                                                                        |

Threads `1a2b0bb09056a5e3` and `1a2b1808ef35f6ba`. **Neither link was followed —
Class A.**

**That makes three marketplaces now refusing or suspending DD84**, alongside the
one tracked in T-413/T-416/T-420 whose reason — proof of address not verifiable
as authentic — **is** known. T-427.

**The shape repeats and is worth naming: two of the three refusals state no
reason in the mail itself.** T-413's reason only became known because the owner
had written it out in his own sent message. **A refusal whose reason lives only
behind a console sign-in is, from this record's position, a refusal with no
reason at all.**

---

## 4. A correction to this record's account of the cards

**Earlier briefs described "two cards declined" and "a second card locked". The
second card is not locked — it is being switched on and off deliberately, and it
is not a business card.**

| Date                             | Event                                                                       |
| -------------------------------- | --------------------------------------------------------------------------- |
| 2026-12-25T03:05:56Z             | Reminder: the **business** debit card remains off, as requested on 12/21    |
| 2026-12-25T13:27:50Z / 13:28:26Z | A **consumer** debit card turned **on**, then **off**, 36 seconds apart     |
| 2026-12-25T15:26:51Z             | **Sixth decline: $26.60**, at a peer-payment merchant, on the business card |
| 2026-12-25T22:36:09Z / 22:36:11Z | The consumer card **on**, then **off**, 2 seconds apart                     |
| 2026-12-26T16:33:25Z / 16:34:32Z | **On**, then **off**                                                        |
| 2026-12-27T19:25:36Z / 19:26:13Z | **On**, then **off**                                                        |
| 2026-12-28T10:24:20Z             | **Off** — four minutes before this run read the mailbox                     |

**Five on-off cycles in four days, each lasting under a minute.** That is not a
locked card; **it reads as someone turning a card on to authorise one
transaction and turning it straight off again.** The off-notice adds that **one
recurring payment is scheduled against it while it is off** — which is T-385's
point for the fourth time: **turning a card off does not stop a recurring
charge.**

**T-422's wording ("both locked") is wrong and is corrected.** The business card
is off since 12-21 and has now declined six times; the consumer card is under
active manual control. **These are two different situations and the record
merged them.**

---

## 5. Everything else in the window

| Source                   | What arrived                                                               | Action                                                                                                                         |
| ------------------------ | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Print-on-demand supplier | An item **returned to stock**, referring to existing orders placed with it | **Not characterised** — the body was read for existence only, and whether DD84 has open orders there is not established. T-428 |
| A card issuer            | Monthly statement ready                                                    | **Figure withheld, A-19.** Thread `1a2b88ce5ed6e65e`                                                                           |
| A hosting platform       | **Approaching the monthly free usage limit**                               | A cost that does not exist yet. T-429. Thread `1a2b52f5394237dd`                                                               |
| Merchant feed platform   | Asks for expedited shipping details on a **second storefront name**        | Second storefront noted, not resolved against the catalogue                                                                    |
| A database platform      | $75 in promotional credits offered                                         | Information only                                                                                                               |
| Payment processor        | Two business-loan marketing mails, 12-25                                   | Information only; DD84 is pursuing SBA 504                                                                                     |
| Freelance marketplace    | Four project-match digests and one message thread                          | **Not DD84 tuning work.** No action                                                                                            |

**Everything else in the three-day window was retail promotion, holiday
greetings from parts vendors, social notifications or personal mail.** Of 98
threads read across two pages, **the business-relevant count is the 14 items
above.**

### Not available this run

**Nothing was unreachable.** Gmail answered on every query. **Sent mail was
checked and is empty for the window** (T-341) — so no reply went out over the
holiday, and the Zelle payment of 12-27 has not been acknowledged to the
customer.

---

## 6. The correction applied to `2026-12-28-cash-review.md`

That file was committed at **10:24Z today, `ae0eeb1`**, and is wrong about the
week's central fact. **It has been corrected in place rather than left to
stand**, with the original claim struck through and the reasoning kept, per
CLAUDE.md.

**What changed:** the `$0.00` revenue line and the "closed $0.00 of revenue"
headline are struck; **$300.00 on 12-27** is recorded; and the structural defect
is named where the revenue section is, so the next run cannot repeat it by
reading only Shopify.

**What did not change:** cash position stays withheld under A-19 and unread in
fact; the receivables, margin and upcoming-spend sections stand as written.
**The $300.00 does not clear $350.00 on T-64 or the $699.00 on T-185** — no
evidence connects it to either, and the memo names a job with **$150 still
owed**, which is a new obligation rather than a settled one.

---

## 7. Drafts prepared — NONE

**No draft was prepared this run, and that is a judgement, not an omission.**

The one message the business plainly owes is an acknowledgement of the $300.00
and a statement of what the remaining $150.00 covers. **It cannot be drafted
without knowing which job it belongs to and what the final tune includes**, and
guessing either would put a figure in front of a paying customer that nobody
authorised. **A-21 has been pending since before this payment arrived.**

---

## 8. For the owner today

1. **A-37 — the front door's platform ends today.** Unchanged from the cash
   review, still first, now with no working day left.
2. **$150.00 is owed on a job that was paid $300.00 yesterday** (T-430) — and
   DD84 has not replied. **This is the only live customer thread in the
   window.**
3. **The revenue line has been wrong every week** (T-425). Until Zelle receipts
   are joined to the revenue figure, every "revenue closed" number this record
   has published understates the business.
4. **A-21 — price the December work**, which now blocks a reply to a paying
   customer rather than just an invoice.

**New leads: 0. New tasks: 6 (T-425 to T-430). Drafts awaiting approval to
send: 0.**
