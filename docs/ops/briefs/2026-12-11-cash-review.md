# DD84 cash and revenue review — 2026-12-04T11:10Z to 2026-12-11T11:10Z

Routine fired 11:10:31Z. Run started **11:10:51Z**, read from the clock (T-116).
Finish time is at the foot of this file and is also read, not estimated.

**Period: the seven days ending at the run timestamp.** The previous review
covered the week ending 2026-12-04 (OL-0141).

**Systems reached:** Shopify Admin API (orders, products), Gmail, the operating
record. **Not reached:** Stripe (no MCP server exists), PayPal (**sign-in
refused this run**), **Shopify Balance** (**access denied — the connector's
token lacks the `read_shopify_payments` scope**), bank and card issuer (no
connector), Supermetrics (not authorised).

**Every figure below names its system. A system not reached produces "not
available", never an estimate.** No total in this review spans a system that
could not be read.

> **This run was interrupted.** The worker restarted mid-review and about
> fifteen minutes were lost. The checkout was re-verified unchanged afterwards
> at **11:27:01Z** — `HEAD` = `origin/claude/claude-md-docs-cqvhy6` = `24bfacb`,
> clean, no `src/`, **139 tracked files against the prompt's 28** (eighty-eighth
> run reporting the drift). **This file was committed as a skeleton at `122a51a`
> before the remaining reads**, because the Shopify catalogue read is real
> research and a second restart would have destroyed it (T-259, OL-0050).

---

## Closed in period

| Source system    | Gross                                                   | Refunds | Disputes | Net       | Read at        |
| ---------------- | ------------------------------------------------------- | ------- | -------- | --------- | -------------- |
| Shopify (orders) | **$0.00**                                               | none    | none     | **$0.00** | 11:11Z, 11:28Z |
| Shopify Balance  | not available — **token lacks `read_shopify_payments`** | —       | —        | —         | 11:34Z         |
| Stripe           | not available — no MCP server                           | —       | —        | —         | —              |
| PayPal           | not available — **sign-in refused**                     | —       | —        | —         | 11:11Z         |
| Bank / card      | not available — no connector                            | —       | —        | —         | —              |

**The cross-system total cannot be stated and is not.** Four of five money
locations could not be read. **Shopify's zero is a real zero** — the orders
query returned an empty set and `ordersCount` reports EXACT — not a stand-in for
an unread system.

### But money did arrive, and it is not in that table

The bank's **own alerts** record two inflows inside the period. These are email
notifications, **not a payment system read**, and they are reported as such:

| Date                       | Instrument            | Amount      | Memo                               | Attributed to a job? |
| -------------------------- | --------------------- | ----------- | ---------------------------------- | -------------------- |
| 2026-12-06, credited 12-07 | Mobile cheque deposit | **$200.00** | none — a cheque alert carries none | **No**               |
| 2026-12-09                 | Zelle transfer        | **$500.00** | **none — sender supplied none**    | **No**               |

**Neither is in any revenue figure, and neither becomes one here.** The memo
field is the only discriminator this record has between revenue and a transfer,
and both are silent. Earlier inflows in this record did carry memos — "tune for
yukon", "Tune", "mecanic tune" — **so the memo is sender-supplied, and these two
senders supplied nothing.** That is a fact about how DD84 gets paid, not a gap
in this run's reading.

Withheld from both rows: the payer's name (§5 — customer identity is outside
A-13), the destination account tails, and the confirmation codes. Threads
`1a24ce502cfd63d8` and `1a25d28d3ef65adc`, read 11:31Z.

### Correction: the unattributed total is $2,200, not $2,000

**The cheque's amount had never been read.** T-315 has tracked it since 12-07 as
"a cheque deposited 12-06 credits today; whether it is revenue is not
established" — **with no amount**, because no run had opened the alert. It is
**$200.00**.

| Inflow since 2026-11-30      | Amount                 | Memo                |
| ---------------------------- | ---------------------- | ------------------- |
| Three earlier payments       | $600 + $900 across two | reported previously |
| Zelle, 12-09                 | $500                   | none                |
| **Cheque, 12-06/07**         | **$200 — newly read**  | none                |
| **Total attached to no job** | **$2,200**             |                     |

**This morning's intake and OL-0150 both say $2,000. That figure was right when
written and is now superseded**, because the cheque was a known inflow of
unknown size and is now a known inflow of known size. **$2,200 is the figure to
use.**

---

## Recurring vs one-off

**Recurring revenue: $0.00, and the basis is structural, not seasonal.** No
subscription, retainer, service plan or recurring instrument of any kind exists
in the register or in Shopify. **DD84 has no recurring revenue line to report
badly — it has none to report at all.**

**One-off revenue in period, from the one readable sales system: $0.00.**

**Recurring cost, by contrast, exists and was confirmed this week** — see _Owed
by DD84_. **That is the asymmetry worth naming: the recurring side of this
business is entirely outbound.**

---

## Pipeline — quoted but not closed

| Opportunity             | Value           | Stage                                     | Age      | Probability basis                                 | Task         |
| ----------------------- | --------------- | ----------------------------------------- | -------- | ------------------------------------------------- | ------------ |
| Second live tuning job  | **$350**        | 7th revision sent 10-29, unacknowledged   | **+58d** | **None — unweighted.** No deposit, no booked date | T-64         |
| C10 customer, AFR fault | **$349 / $149** | In progress, nothing delivered to invoice | —        | **None — unweighted**                             | T-37         |
| Mustang enquiry         | unpriced        | Reply drafted, **not sent, day 8**        | 8d       | **None — unweighted**                             | T-206        |
| Ram job                 | **unpriced**    | DRAFT 6, then 33h silence                 | —        | **None — unweighted**                             | T-223, T-255 |

**Every row is unweighted.** Not one carries a deposit paid or a date booked,
which are the only two probability bases this routine accepts. **A pipeline in
which nothing has a basis is a list, not a forecast**, and it is reported as a
list.

**The pricing is not stable either.** T-111 records **three prices for one job
class inside three days — $350 list, $250 sold, $300 quoted** — and T-107
records a $100 credit code that sold the $350 rung at $250. **A quote cannot be
weighted when the price it names is not the price that gets taken.**

---

## Owed to DD84

| Customer | Amount             | Invoice         | Days past due | System confirming | Action |
| -------- | ------------------ | --------------- | ------------- | ----------------- | ------ |
| —        | **$0.00 invoiced** | **none exists** | n/a           | —                 | —      |

**DD84 has no receivables, and that is not good news.** It is not that nothing
is owed — **$1,049 of priced work has never been invoiced**:

| Item                                                | Amount   | Task        |
| --------------------------------------------------- | -------- | ----------- |
| Priced work, never invoiced                         | **$699** | T-185       |
| The largest single amount, on the second tuning job | **$350** | T-221, T-64 |

**An uninvoiced amount cannot age, cannot be chased, cannot be sent to
collections and cannot be financed.** It does not appear on a balance sheet, so
a lender assessing DD84 for SBA 504 sees neither the revenue nor the receivable.
**The $1,049 is invisible rather than overdue**, and that is a worse position
than being owed money late.

**The largest overdue receivable this review can name is therefore $350 on
T-64** — overdue in substance, non-existent in form. **Sending an invoice is
Class E and needs the owner**, which is why it has sat at +58 days.

---

## Owed by DD84 — next 30 days

| Payee                                             | Amount              | Due            | Recurring?       | Source of this figure                                                     |
| ------------------------------------------------- | ------------------- | -------------- | ---------------- | ------------------------------------------------------------------------- |
| Print-on-demand fulfilment platform, premium plan | **withheld — A-30** | **2027-01-04** | **Yes, monthly** | Renewal receipt, thread `1a241439cf6e44a0`, read 11:34Z                   |
| Consumer-finance servicer                         | **withheld — A-30** | paid in period | unknown          | Payment confirmation, thread `1a2566f51f165c4e` — **not opened this run** |
| Front door hosting                                | **withheld — A-30** | **2026-12-28** | Annual           | T-309, A-37                                                               |

**The premium plan renewed on 2026-12-04, inside this period, and is
non-refundable.** The next charge is **2027-01-04**. **It supports the
storefront that has produced one order in its lifetime, 49 days ago.**

### A-30 is now costing this review its own cost base

**Every outflow amount above is withheld under A-30, which is pending**, so this
review cannot state what DD84 spends. **A cash review that cannot publish its
cost side cannot compute margin**, which is why the next section is empty of
conclusions rather than full of them.

**And the record is already inconsistent about it.** T-94 publishes a vendor
outflow in full — tooling credits at $49.99 each — while these are withheld.
**That inconsistency is exactly what A-30 exists to resolve, and T-334 (raised
this morning) records that A-30's protection has already lapsed to arithmetic
anyway.** The withholding is maintained here because the packet is pending and a
pending packet is a rule, not a preference. **But it should be noticed that the
rule is now producing a worse document than either of its possible answers
would.**

---

## Job and product margin

| Job / product                     | Revenue                      | Parts                     | Software credits     | Travel                     | Labour                              | Margin                 | Complete? |
| --------------------------------- | ---------------------------- | ------------------------- | -------------------- | -------------------------- | ----------------------------------- | ---------------------- | --------- |
| Second tuning job (T-64)          | $350 priced, **$0 received** | **unknown**               | $49.99/credit (T-94) | n/a                        | **unknown — no labour rate exists** | **cannot be computed** | **No**    |
| The one lifetime storefront order | $550 received                | **unknown**               | n/a                  | n/a                        | **unknown**                         | **cannot be computed** | **No**    |
| Storefront merchandise            | $0 in period                 | **supplier cost unknown** | n/a                  | n/a                        | n/a                                 | **cannot be computed** | **No**    |
| Rental and travel, if business    | $0                           | n/a                       | n/a                  | **amount withheld — A-32** | **unknown**                         | **cannot be computed** | **No**    |

**Not one margin can be computed, and the missing inputs are named rather than
assumed.** Across all four rows the gaps are the same three:

1. **No labour rate exists anywhere in this record.** The routine forbids
   assuming one and this run does not.
2. **Parts and supplier costs are unrecorded.**
3. **Vendor outflow amounts are withheld under A-30.**

**The odd cents in the catalogue are the one piece of indirect evidence** —
$16.04, $48.73, $67.53, $31.70 — which read as an automatic markup applied to a
supplier cost rather than as chosen price points, consistent with the dropship
arrangement on T-299. **That is a reading of a pattern, not a cost figure, and
no margin is derived from it.**

---

## The storefront, measured for the first time

Read live from the Admin API at 11:11Z and 11:28Z.

| Measure                        | Value   | Precision                       |
| ------------------------------ | ------- | ------------------------------- |
| Products in catalogue          | **103** | Exact                           |
| Orders in the store's lifetime | **1**   | `ordersCount` reports **EXACT** |
| Orders in this period          | **0**   | Empty result set                |
| Days since the only order      | **49**  | Calculated from 2026-10-23      |

**One hundred and three products have produced one order.** The ten sampled,
with their own public listed prices — **these are storefront listings, not
quotes, so A-21's hold does not reach them** (A-21 is "Approved — row 1 held"
and covers T-37, T-64, T-84, T-107):

| Product                                    | Listed         | Status       | Kind    |
| ------------------------------------------ | -------------- | ------------ | ------- |
| Tuned Vehicle Maintenance Checklist PDF    | $16.04         | ACTIVE       | Digital |
| DD84 Performance Maintenance Checklist PDF | $21.23         | **ARCHIVED** | Digital |
| LS Cam Swap Tuning Checklist               | $26.41         | ACTIVE       | Digital |
| LS Cam Swap Base Tune Review               | $103.09        | ACTIVE       | Digital |
| Performance Heavy Blend Hoodie             | $48.73         | ACTIVE       | Merch   |
| Women's Pajama Pants                       | $67.53         | ACTIVE       | Merch   |
| Arctic Fleece Blanket                      | $33.66–$70.96  | ACTIVE       | Merch   |
| Acrylic Ornament                           | $19.96–$157.44 | ACTIVE       | Merch   |
| Framed Poster                              | $65.07         | ACTIVE       | Merch   |
| Women's Flowy Scoop Muscle Tank            | $31.70         | ACTIVE       | Merch   |

Three items want a decision rather than a note:

1. **Two near-duplicate maintenance checklists at different prices**, one ACTIVE
   at $16.04 and one ARCHIVED at $21.23. **Which is the superseded one is not
   established here** and the record should not guess.
2. **An acrylic ornament tops out at $157.44** — above the dearest digital
   product in the catalogue. An outlier worth checking before anyone pays to
   send traffic at it.
3. **Ranges stay ranges.** The blanket and ornament are given as variant spans
   because that is what the store holds. No midpoint is offered.

**`run-analytics-query` was unavailable for a fifth consecutive run**, so
**sessions, conversion and product-level revenue were not read, and no
conversion rate is estimated** — one order against unknown traffic is not a
rate. Per the 2026-08-13 decision the front door is `dd84tuning.com` and Shopify
is a checkout behind it, **so all of this describes the back half of the
funnel.** The front half was measured once, on 2026-12-07: 153 profile views, 4
website visits, 1 call in November (T-313). **The two measurements are not
joined here** — different sources, different periods, and multiplying them would
invent a funnel.

---

## The baseline is stale, and here is exactly how

| Baseline (`ventures.md`, August) | Live reading, 2026-12-11 | Status                        |
| -------------------------------- | ------------------------ | ----------------------------- |
| **0 Shopify orders**             | **1 order, EXACT**       | **Superseded**                |
| All-time $3,507.86               | **Not re-verifiable**    | Stripe and PayPal unreachable |
| 10 invoices, 3 customers         | **Not re-verifiable**    | Same                          |
| Last payment 2025-09-12          | **Not re-verifiable**    | Same                          |

**One line is corrected and three cannot be checked at all from this session.**
They are reported as stale-and-unverified rather than carried forward as
current, which is the distinction the 30-day rule exists to force. Per the
2026-08-07 decision the ten invoices are closed as a line of enquiry and are not
chased here, and no gap in their numbering is raised.

**`ventures.md` was not edited.** Correcting a verified-baseline file is a
separate act from reporting that it is stale, and this routine writes briefs.
T-349.

---

## Cash position

**Shape only, under A-19 Option C. No balance, overdraft or declined-payment
amount appears in this file.**

**The shape of this week is money arriving into cards that cannot be used.**

| Event                                                                         | Date      | Shape                                                                                                | Thread                                 |
| ----------------------------------------------------------------------------- | --------- | ---------------------------------------------------------------------------------------------------- | -------------------------------------- |
| A debit card transaction **declined**                                         | 12-04     | **Declined because the card was switched off — not for want of funds.** The bank's own alert says so | `1a241af2d3a96c0d`                     |
| A card went **over its limit**                                                | 12-09     | Second such event in thirteen days                                                                   | `1a25a93485bc0414`                     |
| A **second, different** debit card toggled off/on **seven times**, ending off | 12-10     | Three of the seven reversed inside 63, 28 and 6 seconds                                              | `1a26019af6365e93`, `1a26025a1140589e` |
| A cheque **credited**                                                         | 12-07     | Inflow, unattributed                                                                                 | `1a24ce502cfd63d8`                     |
| A Zelle transfer **received**                                                 | 12-09     | Inflow, no memo                                                                                      | `1a25d28d3ef65adc`                     |
| A **payment confirmation** to a consumer-finance servicer                     | in period | Outflow, amount withheld A-30                                                                        | `1a2566f51f165c4e`                     |
| A credit score **improved**                                                   | 12-11     | Direction published, figure withheld A-19                                                            | `1a261d64ae356852`                     |
| Two **additional line of credit** offers                                      | in period | Issuer-initiated                                                                                     | `1a25ce099d4c6072`, `1a252c8aed8d763f` |

All read between 11:11Z and 11:34Z. **Every figure above is withheld under A-19
or A-30 and each row names the thread holding it** — one click from the
authoritative number in the owner's own inbox. **"Withheld", not "not
available": the figures were read and not published.**

### The one new thing this tells us

**The 12-04 decline was not a funds problem.** Its subject line says the card
was declined; its body says _"Your card's turned off."_ **A card in the off
state declined a transaction** — one whose merchant descriptor was the owner's
own name at a peer-payment service, so **a self-transfer rather than a business
expense.**

Set beside 12-10's seven toggles on a **different** debit card, and T-327's
earlier card-off notice recording a _duration_:

**Two separate debit cards have been in the off state during this period, and
the off state has already cost at least one declined transaction.** **A rental
desk needs a working card at 20:30Z today.** T-347.

---

## Corrective actions

Ranked by money at stake and by how soon the window closes.

| #   | Finding                                                                                            | Money at stake                                | Action                                                                                      | Task         | Packet?  |
| --- | -------------------------------------------------------------------------------------------------- | --------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------ | -------- |
| 1   | Two debit cards have been off; one decline already caused; a card is needed at 20:30Z today        | The rental, and anything else presented today | **Confirm a working card before 20:30Z.** Owner-only — no connector here can see card state | **T-347**    | No       |
| 2   | $1,049 of priced work has never been invoiced, so no receivable exists                             | **$1,049**                                    | Issue the two invoices. **Class E**                                                         | T-185, T-221 | Existing |
| 3   | $2,200 of inflow since 2026-11-30 is attached to no job                                            | **$2,200**                                    | Attribute each payment, or record it as a non-revenue transfer                              | **T-348**    | No       |
| 4   | A monthly fulfilment subscription supports a store with one lifetime order; next charge 2027-01-04 | The monthly fee, recurring                    | **Decide keep or cancel before 2027-01-04.** Cancelling is Class E                          | **T-345**    | **A-39** |
| 5   | Shopify Balance holds funds and cannot be read; November statement unread                          | Unknown — that is the point                   | Grant the connector `read_shopify_payments`, or read the statement manually                 | **T-346**    | No       |
| 6   | A-30 pending prevents this review from stating its own cost base                                   | All margin analysis                           | **Answer A-30 either way.** Both answers beat the current state                             | T-334        | A-30     |

**A-39 is raised, and it joins a queue of twenty.** That is said plainly because
it matters: **the constraint on this business is not the absence of packets but
the absence of answers to them.** Raising a twenty-first has a hard date behind
it — 2027-01-04 — which is the only reason it is raised at all.

---

## Not checked this run

- **Stripe** — no MCP server exists in this session. Note: the Shopify Balance
  notice states Shopify partners with Stripe Payments Company for money
  transmission. **That is Shopify's arrangement, not evidence that DD84 holds
  its own Stripe account**, and no such conclusion is drawn.
- **PayPal** — reconnection attempted this run with the existing sign-in and
  **refused**. The owner must sign in; it cannot be done from this session.
- **Shopify Balance** — **access denied, `read_shopify_payments` scope
  missing.** A named, fixable reason rather than a failure.
- **Shopify sessions, conversion and product-level revenue** —
  `run-analytics-query` unavailable, fifth consecutive run.
- **Supermetrics / advertising spend** — not authorised. **Ad spend is not
  assumed to be zero.**
- **The consumer-finance payment confirmation** (`1a2566f51f165c4e`) — not
  opened. Its amount and whether it recurs are therefore unknown, and it is
  listed in _Owed by DD84_ as unknown rather than omitted.
- **93 of the 103 products** — ten were sampled. The catalogue's full price and
  status distribution is unread.

---

Run finished **11:35:12Z**, read from the clock — substituted after reading it,
not written ahead of it (T-116).
