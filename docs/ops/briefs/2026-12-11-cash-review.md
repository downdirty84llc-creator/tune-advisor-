# DD84 cash and revenue review — 2026-12-04T11:10Z to 2026-12-11T11:10Z

Routine fired 11:10:31Z. Run started **11:10:51Z**, read from the clock (T-116).
Finish time appears at the foot of this file and is also read, not estimated.

**Period: the seven days ending at the run timestamp.** The previous review
covered the week ending 2026-12-04 (OL-0141).

**Systems reached:** Shopify (Admin API), the operating record, Gmail. **Not
reached:** Stripe (no MCP server exists), PayPal (**sign-in refused this run** —
see below), bank and card issuer (no connector of any kind), Supermetrics (not
authorised).

**Every figure below names its system. A system not reached produces "not
available", never an estimate.** No total in this review spans a system that
could not be read.

> **This run was interrupted.** The worker restarted mid-review and about
> fifteen minutes were lost. The checkout was re-verified unchanged afterwards
> at **11:27:01Z** — `HEAD` = `origin/claude/claude-md-docs-cqvhy6` = `24bfacb`,
> clean, no `src/`, **139 tracked files against the prompt's 28** (eighty-eighth
> run reporting the drift). **This file was committed as a skeleton before the
> remaining reads**, because the Shopify catalogue read below is real research
> and a second restart would have destroyed it (T-259, OL-0050).

---

## Closed in period

| Source system | Gross                               | Refunds | Disputes | Net       | Read at           |
| ------------- | ----------------------------------- | ------- | -------- | --------- | ----------------- |
| Shopify       | **$0.00**                           | none    | none     | **$0.00** | 11:11Z and 11:28Z |
| Stripe        | not available — no MCP server       | —       | —        | —         | —                 |
| PayPal        | not available — **sign-in refused** | —       | —        | —         | 11:11Z            |
| Bank / card   | not available — no connector        | —       | —        | —         | —                 |

**The total is partial and cannot be stated.** Three of the four payment paths
could not be read, so there is no all-system revenue figure for this week and
none is offered. **Shopify's zero is a real zero** — the orders query returned
an empty set and `ordersCount` reports EXACT — not a stand-in for an unread
system.

**Nothing was reconciled against anything**, because only one payment system
answered. There is therefore no double-count risk this week and no claim that
there isn't one.

---

## The baseline is stale, and here is exactly how

`docs/agents/ventures.md` carries the verified August baseline. **The 30-day
re-verification rule makes it stale**, and one line of it is now demonstrably
wrong:

| Baseline (August)        | Live reading (2026-12-11)        | Status                        |
| ------------------------ | -------------------------------- | ----------------------------- |
| **0 Shopify orders**     | **1 order, `ordersCount` EXACT** | **Superseded**                |
| All-time $3,507.86       | Not re-verifiable this run       | Stripe and PayPal unreachable |
| 10 invoices, 3 customers | Not re-verifiable this run       | Same                          |
| Last payment 2025-09-12  | Not re-verifiable this run       | Same                          |

**The Shopify line is corrected: the store has taken one order in its lifetime**
— #1001, 2026-10-23, **$550**, paid. **The other three lines cannot be
re-verified from this session at all**, because the systems that hold them have
no reachable connector. They are therefore reported as stale-and-unverified
rather than carried forward as current, which is the distinction the 30-day rule
exists to force.

---

## The storefront, measured for the first time

Read live from the Admin API at 11:11Z and 11:28Z.

| Measure                        | Value   | Precision                       |
| ------------------------------ | ------- | ------------------------------- |
| Products in catalogue          | **103** | Exact count                     |
| Orders in the store's lifetime | **1**   | `ordersCount` reports **EXACT** |
| Orders in this period          | **0**   | Empty result set                |
| Days since the only order      | **49**  | Calculated from 2026-10-23      |

**One hundred and three products have produced one order.** That is the finding
of this review, and it is a measurement rather than an impression because the
API reports the order count as exact rather than approximate.

The ten products sampled, with their own listed prices — **these are public
storefront listings, not quotes, so A-21's hold on quoting the two delivered
jobs does not reach them** (A-21 is "Approved — row 1 held" and covers T-37,
T-64, T-84, T-107):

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

Three things in that table are worth a decision rather than a note:

1. **Two near-duplicate maintenance checklists exist at different prices**, one
   ACTIVE at $16.04 and one ARCHIVED at $21.23. **Whether the archived one is
   the superseded version or the better one is not established here**, and the
   record should not guess.
2. **The prices carry odd cents** — $16.04, $48.73, $67.53, $31.70. That is the
   signature of an automatic markup applied to a supplier cost, not of chosen
   price points. **It is consistent with the dropship arrangement already on the
   board** (T-299) and inconsistent with deliberate pricing.
3. **An acrylic ornament tops out at $157.44.** Against a catalogue whose next
   dearest item is a $103.09 digital review, that is an outlier worth checking
   before anyone pays to drive traffic at it.

**Ranges stay ranges above.** The blanket and ornament are listed as their
variant spans because that is what the store holds; no midpoint is given.

### What could not be read about the storefront

**`run-analytics-query` was unavailable for a fifth consecutive run**, so
**sessions, conversion rate and product-level revenue were not read.** Orders
came from the Admin API's own `orders` and `ordersCount` fields instead. **There
is therefore no conversion figure in this review, and none is estimated from the
order count** — one order against unknown traffic is not a conversion rate.

Per the 2026-08-13 owner decision, `dd84tuning.com` is the front door and
Shopify is a checkout behind it, **so everything in this section describes the
back half of the funnel only.** The front half was measured once, on 2026-12-07
(T-313): 153 profile views, 4 website visits, 1 call in November. **Those two
measurements have never been joined, and this run does not join them** —
different sources, different periods, and multiplying them would invent a
funnel.

---

## Recurring vs one-off

**Recurring revenue: $0.00, and the basis is that no recurring instrument
exists.** No subscription, retainer or plan is recorded anywhere in the
register, and Shopify shows no subscription contracts. **This is a structural
fact about DD84, not a reading of a bad week.**

**One-off revenue in period: $0.00 from the one readable system.**

---

## Pipeline — quoted but not closed

| Opportunity                                | Value | Stage | Age | Probability basis | Task |
| ------------------------------------------ | ----- | ----- | --- | ----------------- | ---- |
| _pending — register pass not yet complete_ |       |       |     |                   |      |

---

## Owed to DD84

| Customer  | Amount | Invoice | Days past due | System confirming | Action |
| --------- | ------ | ------- | ------------- | ----------------- | ------ |
| _pending_ |        |         |               |                   |        |

---

## Owed by DD84 — next 30 days

| Payee                                   | Amount | Due | Recurring? | Source of this figure |
| --------------------------------------- | ------ | --- | ---------- | --------------------- |
| _pending — Gmail pass not yet complete_ |        |     |            |                       |

---

## Job and product margin

| Job / product | Revenue | Parts | Software credits | Travel | Labour | Margin | Complete? |
| ------------- | ------- | ----- | ---------------- | ------ | ------ | ------ | --------- |
| _pending_     |         |       |                  |        |        |        |           |

---

## Cash position

_pending — written as shape only, under A-19 Option C._

---

## Corrective actions

_pending._

---

## Not checked this run

_pending._
