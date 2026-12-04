# DD84 cash and revenue review — seven days to 2026-12-04

Run 11:10:59Z–FINISH_PENDING. **Both read from the clock** (T-116). Routine
fired 11:10:49Z against a Friday 11:10Z schedule.

**Period: 2026-11-27T11:11Z to 2026-12-04T11:11Z.**

**Systems reached:** Shopify (11:12Z and 11:37–11:39Z), Gmail (11:40–11:46Z),
the operating record. **Not reached:** **Stripe** (no MCP server exists),
**PayPal** (sign-in refused when retried this run at 11:12Z — it needs
re-authorising), the bank, the card issuer, the prepaid provider, Square, Melio,
Capital on Tap (no connector).

**Class A** — read and calculated. **No money was moved. Nothing was charged,
refunded, transferred, subscribed or cancelled. No payment system was written
to.**

Checkout verified: `HEAD` = `origin/claude/claude-md-docs-cqvhy6` =
**`458a1f0`**, clean, no `src/`, **127 tracked files against the prompt's 28 —
seventy-sixth run reporting the drift** (A-10). **A worker restart landed at
about 11:12Z**, after the first Shopify read and before any writing; **the
checkout was re-verified at 11:36:11Z and was unchanged.** The restart cost
about twenty-four minutes of wall clock.

**Every figure below names its system and a read time. A system not reached
produces "not available", never an estimate.**

---

## 1. The finding: the funnel's entry point is scheduled to switch off on 2026-12-28

**Thread `1a22d776422df108`, 2026-11-30T17:18:48Z, still UNREAD, read here at
11:41Z:**

> "Your … subscription from [an overseas vendor] on [the app store] **will be
> canceled on Dec 28, 2026. No refunds will be issued.**"

**The standing owner decision of 2026-08-13 is that `dd84tuning.com` is that
vendor's site and is DD84's front door**, with Shopify a checkout behind it.
**T-103 reasons from exactly that decision.** So this is not a software
cancellation — **it is the thing enquiries arrive through.**

**And enquiries do arrive through it.** Today's lead — a 2003 Mustang with a
5.3-litre swap, the best-qualified enquiry on this board — **came through DD84's
own website contact form** (T-303), and T-308 established this morning that the
form mails from a no-reply address. **The one channel that produced a qualified
buyer this week is scheduled off in twenty-four days.**

### Two notices, recorded twice, and they are one subscription

| Date           | Notice                                                        | Recorded as  |
| -------------- | ------------------------------------------------------------- | ------------ |
| **2026-10-28** | Renewed on a **backup** card; primary refused                 | **T-103**    |
| **2026-11-28** | Renewed on a **backup** card again; **primary refused again** | 11-30 intake |
| **2026-11-30** | **Will be cancelled 2026-12-28. No refunds.**                 | **T-286**    |

**The 11-28 renewal receipt and the 11-30 cancellation notice carry the same
order number** — order number withheld under §5 — **and that order dates from
2026-09-04.** **They are one subscription, and the record holds them as two
unrelated findings in two different runs.** **T-309.**

### A correction

**The 2026-11-30 intake wrote that the 11-28 failure was "the second occurrence,
on a different service and different cards."** **The service is not different.**
Both receipts name the same subscription product, and the order number ties the
11-28 charge to the same order as the cancellation. **The cards may differ; the
service does not.** Corrected here on the evidence of both receipts read in
full.

### What is not asserted

**The notice does not say who cancelled it or why.** It may be the owner's own
cancellation; it may be a consequence of two cycles of primary-card failure.
**Adjacency is not mechanism and neither is claimed** — the 12-01 intake made
the same refusal and was right to.

**Nor is it established that the published site goes down with the
subscription.** That depends on the vendor's terms, **which cannot be read from
here**: T-98 records an empty allowed-hosts list and A-27 asks for the five
hosts that would fix it. **"The front door lapses" is the risk to establish, not
a fact to report.**

---

## 2. Closed in period

| Source system                       | Gross      | Refunds | Disputes | Net        | Read at              |
| ----------------------------------- | ---------- | ------- | -------- | ---------- | -------------------- |
| **Bank, person-to-person transfer** | **$1,500** | None    | None     | **$1,500** | **From mail bodies** |
| **Shopify**                         | **Zero**   | Zero    | Zero     | **Zero**   | **Live 11:12Z**      |
| Stripe                              | n/a        | n/a     | n/a      | n/a        | **Not available**    |
| PayPal                              | n/a        | n/a     | n/a      | n/a        | **Not available**    |

**The total is partial and must be read as partial.** Two payment systems that
could hold DD84 revenue were not reached, so **$1,500 is the floor of this
week's revenue, not its measure.**

**The three payments, each read from a mail body, not from a payment system:**

| Date           | Amount   | Memo             | Attributed to a job? |
| -------------- | -------- | ---------------- | -------------------- |
| **2026-11-30** | **$600** | "tune for yukon" | **No** — T-273       |
| **2026-12-02** | **$550** | "Tune"           | **No** — T-296       |
| **2026-12-02** | **$350** | "Tune"           | **No** — T-297       |

**Shopify, read live, agrees and is correct.**
`FROM payments … GROUP BY payment_gateway SINCE -7d` returned **zero rows** at
11:38Z — no gateway transaction of any kind in the period. **Zero orders, zero
customers, zero items, zero discounts, zero reversals** at 11:12Z.

**So the whole of this week's revenue arrived outside every system this platform
can read.** T-274 records the defect; **this is the first cash review in which
the entire period's revenue sits in that blind spot.**

### Against the baseline

| Figure                                | Value                                       | Verified       |
| ------------------------------------- | ------------------------------------------- | -------------- |
| All-time revenue, registry baseline   | **$3,507.86**                               | **2026-08-03** |
| Payments since the baseline, registry | **+$2,100.00 charged, +$2,080.31 received** | **2026-10-30** |
| **This period**                       | **+$1,500**                                 | **Today**      |

**This week is 43% of the August baseline** ($1,500 against $3,507.86) **and 27%
of the registry's derived all-time charged figure** ($1,500 against $5,607.86).
**Both ratios are stated with their bases because the two denominators are not
the same kind of number.**

**Derived, and labelled as derived as the registry labels its own:** all-time
charged becomes **$7,107.86**. **It carries the baseline's unverified basis** —
$3,507.86 was read on 2026-08-03 from a system this session cannot reach, on a
basis (invoiced, collected or net) recorded nowhere. **It is not a reconciled
figure and must not be presented as one.**

### What could and could not be re-verified

**The 30-day rule bites on almost all of it.**

| Registry figure                      | Age          | Re-verified today?                                       |
| ------------------------------------ | ------------ | -------------------------------------------------------- |
| **Shopify orders all time: 1, $550** | 36 days      | **YES — confirmed live.** 400-day read: 1 order, $550    |
| All-time revenue $3,507.86           | **123 days** | **No** — the system that holds it is unreachable         |
| Payments since baseline, +$2,100.00  | **35 days**  | **No** — bank and Stripe unreachable                     |
| Average, largest, concentration      | **123 days** | **No** — and the registry already says not to quote them |

**One component of this registry's revenue is re-verifiable from inside a
session, and it was re-verified today.** A 400-day Shopify read at 11:39Z
returns **one order, $550, one customer, two items**, with fourteen of fifteen
months at zero — **agreeing with the registry's corrected row to the dollar.**
**Everything else rests on a mail body or on a system no session can reach.**
**T-311.**

---

## 3. Recurring vs one-off

**Recurring revenue: none. Zero, exact.** No subscription, retainer or plan
bills any customer. Basis: **no recurring product exists in Shopify** (live
11:12Z, zero orders of any kind in the period and one order in 400 days), **and
no retainer appears anywhere in the register.**

**One-off revenue: the whole $1,500.** **Three payments, three different
customers, no repeat.**

**That is the forecasting problem in one line.** **Every dollar this business
has taken in five weeks has had to be won again from scratch**, and the channel
that wins it is in §1.

---

## 4. Pipeline — quoted but not closed

| Customer / opportunity | Value             | Stage                            | Age          | Probability basis                             | Task      |
| ---------------------- | ----------------- | -------------------------------- | ------------ | --------------------------------------------- | --------- |
| **Mustang 5.3 swap**   | **Unpriced**      | Enquiry, reply drafted not sent  | **~20h**     | **None** — unweighted. Wrote through the form | **T-303** |
| C10 — AFR fault        | **$349 / $149**   | Priced, nothing delivered        | **+55 days** | **None recorded** — unweighted                | T-37      |
| Ram job                | **Unpriced**      | Draft 6 sent, then silence       | **~6 days**  | **None** — unweighted                         | T-223     |
| Silverado              | **Unpriced**      | **Delivered 11-20/11-21**        | **+14 days** | Work is done; no price exists                 | T-224     |
| Gig-platform prospect  | **Unpriced**      | Owner replied in 14 min, silence | **4 days**   | **None** — unweighted                         | T-285     |
| Deceleration-tune job  | **Not priceable** | **Held pending A-36**            | 1 day        | Vendor engaged; policy undecided              | T-304     |

**Every row in this pipeline is unweighted.** Not one carries a deposit, a
booked date or a signed quote — **the three facts that would make a probability
anything but a feeling.** The routine's rule is that a value with no basis is
listed unweighted, and **six of six are.**

**Two of them are delivered work.** T-224's Silverado calibration went out
fourteen days ago and has no price. **That is not pipeline; it is unbilled
revenue sitting in the pipeline column because no rung exists to move it.**

---

## 5. Owed to DD84

| Customer      | Amount          | Invoice         | Days past due | System confirming                     | Action                       |
| ------------- | --------------- | --------------- | ------------- | ------------------------------------- | ---------------------------- |
| **T-64**      | **$350**        | **None exists** | **+51**       | **None — nothing to confirm against** | **A-21 row 1, then invoice** |
| **T-185**     | **$699**        | **None exists** | **+18**       | **None**                              | **Invoice (Class E)**        |
| T-224 / T-206 | **Unpriced**    | None exists     | +14           | None                                  | **A-21 row 1**               |
| T-37          | **$349 / $149** | None exists     | +55           | None                                  | Deliver, or close the quote  |

**$1,049 of priced work has no invoice anywhere** — $350 on T-64 and $699 on
T-185. **The largest overdue receivable is T-185's $699**, eighteen days past
due, and **it is overdue against a date this record set, not against terms a
customer agreed**, because no invoice was ever raised.

**No collection chase is drafted here**, and that is deliberate: the follow-up
routine owns chases, and **this routine's own rule forbids chasing money a
payment system has not confirmed is still open.** **Stripe and PayPal were both
unreachable, so nothing is confirmed and nothing is chased.**

**And a receivable may already have been paid.** **One of the 12-02 payments is
$350 — exactly T-64's approved price.** **Confirming or ruling that out takes
one look at the payer's name**, which this routine will not publish and the
owner can read in a second (T-297).

---

## 6. Owed by DD84 — next 30 days

| Payee                            | Amount                       | Due             | Recurring? | Source of this figure                                     |
| -------------------------------- | ---------------------------- | --------------- | ---------- | --------------------------------------------------------- |
| **Print-on-demand platform**     | **Not stated in the notice** | **TODAY**       | Monthly    | Thread `1a23c1af13c7b081`, read by today's intake (T-306) |
| **Card issuer**                  | **Withheld, A-19**           | **2026-12-07**  | Monthly    | Thread `1a2386d78e0dbb5d` (T-302)                         |
| **Front-door site subscription** | **Withheld, A-30**           | **~2026-12-28** | Monthly    | Thread `1a221917e3804380`, read 11:40Z                    |
| Tuning-credit vendor             | **Withheld, A-30**           | On purchase     | No         | Order notices; unit price $49.99 (T-94)                   |

**The print-on-demand renewal is today and is explicitly non-refundable. No
amount appears in the message, so none is published — unknown, not zero, and not
withheld.** Those are three different statements and this record keeps them
apart.

**The front-door line is the one that changes.** **T-103 records that the
October receipt carried no amount: "The amount is not in the receipt and is not
estimated."** **The 2026-11-28 receipt does carry it** — a stated per-cycle
price with tax shown as zero. **So the figure T-103 has been missing since
October now exists in the inbox, and A-30 is the packet that decides whether it
may be written here.** **Answering A-30 lets `ventures.md`'s cost side carry the
front door for the first time; it currently has no line for it at all.**
**T-310.**

**And if the cancellation stands, there is no 12-28 charge** — which is a saving
of exactly the kind nobody wants.

---

## 7. Job and product margin

| Job / product    | Revenue  | Parts      | Software credits         | Travel            | Labour                | Margin             | Complete? |
| ---------------- | -------- | ---------- | ------------------------ | ----------------- | --------------------- | ------------------ | --------- |
| 11-30 payment    | **$600** | None known | **Unknown** — A-30, T-36 | **None recorded** | **No hours recorded** | **Not computable** | **No**    |
| 12-02 payment    | **$550** | None known | **Unknown** — A-30, T-36 | **None recorded** | **No hours recorded** | **Not computable** | **No**    |
| 12-02 payment    | **$350** | None known | **Unknown** — A-30, T-36 | **None recorded** | **No hours recorded** | **Not computable** | **No**    |
| Storefront order | **$550** | Digital    | Not applicable           | None              | **No hours recorded** | **Partial only**   | **No**    |

**Four rows, four incomplete, and the missing inputs are named rather than
assumed.**

- **The jobs are unknown.** None of the three payments is attached to a job, so
  **there is no scope to cost against revenue** — this is a margin problem
  caused by an attribution problem (T-273, T-296, T-297, T-88).
- **Credit consumption per job is unknown** (T-36). The **unit price is on the
  record at $49.99** (T-94); **how many credits a tune consumes is not**, and
  **the purchase totals are withheld under A-30.**
- **No labour cost rate exists anywhere.** The `$75/hr` in the ladder is a
  **price**, set as the transit anchor on 2026-11-13 (OL-0103) — **not a cost**.
  **No hours are recorded against any job**, so no labour cost can be put
  against any revenue. **Assuming one is exactly what this routine forbids.**
- **Travel is no longer the gap it was.** **A rate exists since 2026-11-13** —
  **$599** minimum booked on-site scope, **$75/hr** transit each way door to
  door, transport and lodging **at cost, receipted** (OL-0103). **No job in this
  period recorded any travel**, so the input is not missing by absence of a
  rate; it is zero because nothing was billed.

**The honest conclusion: DD84 took $1,500 this week and cannot say what any of
it cost.** That is not a calculation failure — **the inputs do not exist**, and
two of the three missing ones are a decision away (A-30) or an attribution away
(T-296).

---

## 8. Cash position

**Shape only. Every figure withheld under A-19, Option C.**

| Observation                                                                 | Shape                        | Thread             | Read       |
| --------------------------------------------------------------------------- | ---------------------------- | ------------------ | ---------- |
| The business account alerted **at or below zero**, with collection language | **Overdrawn or at zero**     | `1a231afa2615a71f` | **11:41Z** |
| A card autopay is scheduled 2026-12-07                                      | **An auto-charge pending**   | `1a2386d78e0dbb5d` | **11:41Z** |
| The front door's primary card **refused again on 11-28**                    | **A payment method failing** | `1a221917e3804380` | **11:40Z** |

**Withheld, A-19 — not "not available".** Each figure was read and not
published; the owner is one click from the exact number in his own inbox.

**The shape, in one sentence: money arrived in volume this week and the account
it should be in reads at or below zero, with an auto-charge three days out and a
card that has failed two cycles running.** **A-25 asks whose account is the
business's and now has four candidates** (T-307) — **so "which account the
$1,500 went into" is not answerable from this record either.**

---

## 9. Corrective actions

| #   | Finding                                                                  | Money at stake                     | Action                                                                     | Task      | Packet?                   |
| --- | ------------------------------------------------------------------------ | ---------------------------------- | -------------------------------------------------------------------------- | --------- | ------------------------- |
| 1   | **The front door is scheduled off 2026-12-28**                           | **The lead channel itself**        | Establish whether the published site survives; decide keep or replace      | **T-309** | **A-37 — raised**         |
| 2   | **$1,500 attached to no job**                                            | **$1,500 of margin, unknowable**   | One look at three payer names                                              | T-296     | No                        |
| 3   | **$1,049 of priced work never invoiced**                                 | **$1,049**                         | Invoice T-185; price and invoice T-64                                      | T-185     | **A-21 row 1; Class E**   |
| 4   | **The front door's cost exists in the inbox and cannot be written here** | A monthly cost line, size withheld | Answer A-30, then record it against `ventures.md`                          | **T-310** | **A-30 — pending**        |
| 5   | **The registry's revenue block is past the 30-day rule**                 | The credibility of every total     | Re-verify what can be; mark the rest unverifiable from a session           | **T-311** | No                        |
| 6   | **This week's $1,500 is in no revenue figure anywhere**                  | The registry understates by $1,500 | Update the registry's payments row once attribution lands                  | **T-312** | No                        |
| 7   | **A non-refundable renewal lands today**                                 | **Amount not stated**              | Decide before midnight; it is the only outflow this week still cancellable | T-306     | **Cancelling is Class E** |

---

## 10. Not checked this run

- **Stripe** — **no MCP server exists.** Every Stripe-derived figure is absent,
  not zero: charges, refunds, disputes, invoices, subscriptions, balance and
  payouts.
- **PayPal** — **retried this run at 11:12Z and refused.** The sign-in needs
  renewing before any PayPal invoice, transaction or dispute can be read.
  **Unpaid PayPal invoices are therefore unknown, not absent.**
- **The bank, the card issuer, the prepaid provider, Square, Melio, Capital on
  Tap** — no connector. **Every money figure in this review except Shopify's
  zeros was read from a mail body.**
- **Advertising spend** — **not checked.** The marketing-analytics connector was
  not queried this run, so **ad spend is unknown, not zero.**
- **Unpaid invoices as a system fact** — **not checked**, because no invoicing
  system is reachable. The $1,049 in section 5 is what the register knows, **not
  what an invoicing system confirms.**
- **The vendor's terms on what cancellation does to a published site** — **not
  readable.** T-98, A-27.
- **The tuning-credit balance** — not read; no connector, and the vendor portal
  cannot be fetched.
- **Whether the $350 of 12-02 is T-64's payment** — **not established**, and not
  establishable without matching payer identity.
- **The Gmail sweep** — **53 estimated, 50 returned: a full page.** **A full
  page has not covered the window, it has filled the page** (T-44). Three
  further pages were not taken.
- **The dropship storefront's finances** (T-299) and **the Shopify Balance
  statements** (T-307) — not opened.
- **Supabase** — no tool called.
