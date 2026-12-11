# DD84 inbox and lead intake — 2026-12-11

Routine fired 10:20:32Z. Run started 10:20:55Z, both read from the clock
(T-116). Window: since 2026-12-10T10:21Z, the close of OL-0149 — 24 hours.

Checkout verified before any write: `HEAD` =
`origin/claude/claude-md-docs-cqvhy6` = `de13f2a`, working tree clean, no
`src/`. **137 tracked files against the prompt's 28** — the eighty-sixth
consecutive run reporting that drift, which is the prompt being stale, not the
tree being wrong.

Class A run. Nothing was sent, labelled, filed, trashed, downloaded or followed.
No link in any message below was opened.

---

## The one thing that needs the owner before 15:30 local today

**A car rental picks up today at 15:30, and a debit card was switched off and on
seven times yesterday, ending off.**

Those are two separately-sourced facts that meet at a payment counter this
afternoon. Neither is an inference; the inference I am _not_ making is stated
below.

### The card: seven alerts in under ten hours

All seven alerts are from the same bank automation, concern the same single
debit card, and each says the change was made "as requested". Times are the
alert timestamps:

| #   | Time (UTC, 2026-12-10) | State | Gap since previous |
| --- | ---------------------- | ----- | ------------------ |
| 1   | 13:17:05               | off   | —                  |
| 2   | 13:30:07               | on    | 13 min             |
| 3   | 13:31:10               | off   | **63 seconds**     |
| 4   | 22:54:43               | on    | 9 h 24 min         |
| 5   | 22:55:11               | off   | **28 seconds**     |
| 6   | 23:05:46               | on    | 10 min             |
| 7   | 23:05:52               | off   | **6 seconds**      |

**The card is off.** The last alert in the sequence, at 2026-12-10T23:05:52Z, is
a turn-off, and no later alert exists in the window.

Three times the card was turned on and then off again inside 63, 28 and 6
seconds. The bank's own alert text states that while a card is off it "can't be
used for purchases, at ATMs, or with digital wallets", though recurring
payments, credits, refunds and reversals may still go through.

**What this does not establish.** The alerts attribute every change to a request
and say nothing about who made it or why. Three on-then-immediately-off cycles
are equally consistent with the owner locking the card between uses, with an app
interaction failing and being retried, with someone turning it on to attempt a
single transaction, and with a card-control automation misfiring. **This run
cannot distinguish those and does not pick one.** The timeline is the finding.

Withheld: the card's masked tail and product name (payment detail, §5), the bank
(T-256), and the authenticated card-control links. **The product name identifies
it as a consumer card, not a business card** — which bears on the question in
the next section. Threads `1a26019af6365e93` (four messages) and
`1a26025a1140589e` (three messages).

### The rental: today, 15:30 local, three days

**Correction, made before this brief was reported and after it was first
committed.** The first draft read 15:30 as UTC and told the owner the pick-up
was "in under five hours". **Rental confirmations state local desk time**, and
the desk is in Georgia, which is UTC-5 in December — so 15:30 there is 20:30Z,
**about ten hours after this run, not five.** The direction of the error
matters: it understated the time available, which is the safer direction to be
wrong in but still wrong, and a same-day brief whose clock is off by five hours
is a defect whichever way it leans. **The email did not state a zone**, so the
local reading is the natural one rather than a certainty, and the UTC equivalent
is given above so the owner can check it against the booking rather than trust
this file.

A car rental confirmation arrived 2026-12-10T20:12:40Z, with a travel reminder
on the same reference.

| Field        | Value                                          |
| ------------ | ---------------------------------------------- |
| Pick-up      | **today, 11 December, 15:30 local** (20:30Z)   |
| Drop-off     | 14 December, 15:30 local — same desk           |
| Location     | A rental desk in Athens, Georgia               |
| Vehicle      | "Ford Explorer or similar" — SUV, 7 passengers |
| Transmission | Automatic                                      |

The booking states a physical credit card is required in the main driver's name
with a limit large enough to cover the excess.

That requirement is why the card sequence above matters today rather than in
general. **It does not follow that the toggled card is the card the owner
intends to present** — the booking asks for a credit card and the toggled one is
a debit card. The honest statement is narrower and still worth acting on: **a
card is required at the desk this afternoon, and the only card this record saw
yesterday is off.**

Withheld: the booking reference, the provider's confirmation number, the desk
street address and telephone, the driver's name, and every link in the message
(each carries a tokenised `email=` parameter). Threads `1a261964718d716b` and
`1a261b870e2daf2a`.

### The trip is insured, and that is the strongest evidence it is real

A rental-car protection plan was purchased 2026-12-10T22:30:03Z, covering the
rental. An abandoned booking does not get insured. **The amount was read and is
withheld under A-32**, which is the pending packet covering spending whose
business or personal character is not established — see immediately below. Plan
number withheld. Thread `1a26213f371c415d`.

### Business or personal: still not established, and it now costs something

Four readings point one way, three the other, and **this run asserts neither**:

| Points to personal                                 | Points to business                                      |
| -------------------------------------------------- | ------------------------------------------------------- |
| Booked through a lodging platform's rental channel | Booked on the DD84 business mailbox                     |
| Gmail filed it `CATEGORY_PERSONAL`                 | A travel rate exists since 2026-11-13                   |
| A 7-passenger SUV, not a parts or tow vehicle      | Three days away from the shop is a working trip's shape |
| The toggled card's product name is a consumer card |                                                         |

**Why the answer now has a price.** A travel rate was set on 2026-11-13
(OL-0103): $599 minimum on-site scope, $75/hour transit each way, transport and
lodging at cost and receipted. If this is business travel, it is **the first
on-site job this record would ever have seen**, and the rental and insurance are
billable pass-throughs that need receipting now, not reconstructing in January.
If it is personal, the spend falls under A-32 and should not be in a business
expense trail at all. **Those two handlings are incompatible and the window to
choose cleanly closes when the car is collected.** T-338.

### The calendar does not know about any of it

The calendar was read for 11–18 December and returned **no events** — the
fifteenth consecutive empty reading. A confirmed, insured, three-day commitment
starting this afternoon exists in email and nowhere else. If a customer or
supplier reaches the owner this afternoon, nothing in the scheduling system says
why they are unreachable. T-338.

---

## Also dated today

**A tax form is due today on a trading-platform account.** Subject: "Action
needed: complete your tax form by December 11, 2026". Not read beyond the
subject and sender; the platform is withheld under T-256. **Whether this is a
DD84 obligation or a personal one is not established** — the same open question
as the rental, on a deadline that expires tonight. T-339. Thread
`1a26124948ebd5ad`.

---

## Development continuing against a paused database

Two GitHub notifications report **failed pull-request CI runs on the DD84 AI
tuning repository**, both on the same pull request, at 2026-12-10 and
2026-12-11.

The connection worth stating: **that project's Supabase instance was paused
2026-12-10 at 08:15Z** (T-329, recorded in OL-0149), and these runs failed after
it. **Adjacency is not mechanism** — the failures may have nothing to do with
the pause, and the record should not pretend to know. What is certain is that
work is being pushed to a project whose backing database is paused and must be
unpaused by **2027-12-10** or becomes unrecoverable.

**Neither run could be read.** That repository is outside this session's GitHub
scope, which covers `tune-advisor-` alone. This is a limit, not a lookup that
failed — reporting it as unknown would be accurate and reporting the cause would
be invention. Withheld on judgement: the commit identifiers and the
in-development feature and version strings in the subject lines, which are
unreleased product detail and no approval covers putting them in a public file.
T-340. Threads `1a260b746b2ad1ba`, `1a260842f70fe0ee`.

---

## Financial notices, figures withheld

| Finding                                                          | Handling                                 | Thread             | Task  |
| ---------------------------------------------------------------- | ---------------------------------------- | ------------------ | ----- |
| A card issuer reports the credit score **improved**              | Figure read, **withheld under A-19**     | `1a261d64ae356852` | T-342 |
| A brokerage reports a **trade confirmation** is available online | No amount in the message; money did move | `1a2632015e722e8c` | T-343 |

The credit-score direction is published because the direction is not a figure
and it is the first positive financial signal in this record for some time —
against two card over-limit events in the last fortnight (T-258, T-335) and an
account at or below zero on 2026-12-01 (T-289). DD84 is pursuing SBA 504
financing, so the direction of travel is operationally relevant. **The number
itself is in the thread, one click from the owner's inbox.** Institution names
withheld (T-256).

---

## A defect in this run's own method

The sweep's thread listing reported **`messageCount: 1`** for the two card-alert
threads. They hold **four and three messages**. Every message after the first —
six of the seven card alerts, including the one establishing the card is
currently off — was invisible in the listing and appeared only on a full read.

The tool documents this ("search results are previews that list only some
messages of each thread, and the newest may be missing"), so this is a known
trap this run walked into and climbed out of, not a tool fault. **Had this run
trusted the listing, it would have reported two card events instead of seven and
would have had the final state wrong.** The rule that saved it is the existing
one: read in full anything that might be actionable. The rule now worth adding
is narrower — **`messageCount` in a preview is not a count**, and a thread whose
newest message id differs from its thread id has certainly grown since it
started. Both card threads showed exactly that signature in the listing. T-341.

---

## Window totals

| Query                                         | Result                                    |
| --------------------------------------------- | ----------------------------------------- |
| `category:primary newer_than:1d`              | **zero** — ninth consecutive run          |
| `is:important newer_than:1d`                  | 3                                         |
| `in:sent newer_than:1d`                       | **zero**                                  |
| `newer_than:1d -in:sent -category:promotions` | 30 on a page of 50 — complete set (T-254) |
| `list_drafts newer_than:2d`                   | **zero** — no draft created or changed    |

**Nothing has been sent for seven consecutive days** — 12-04 through 12-11.
Corroborated independently: the SENT label stands at **290 threads / 532
messages**, identical to yesterday's reading, which it could not be if anything
had gone out.

Exact label counts (T-319 — `threadsTotal`, never an estimate):

| Label                       | Threads | Unread | Change since 12-10 |
| --------------------------- | ------- | ------ | ------------------ |
| Respond                     | 35      | 28     | unchanged          |
| Pitch                       | 90      | 77     | unchanged          |
| DRAFT                       | 54      | —      | unchanged          |
| SENT                        | 290     | 8      | unchanged          |
| INBOX                       | 25,360  | 22,908 | **+55 / +55**      |
| DD84 Dyno Facility Outreach | 13      | 0      | unchanged          |

Every inbound item in 24 hours arrived unread and stayed unread. Respond and
Pitch have not moved at all — **the 35 threads waiting for a reply are the same
35, and the 54 drafts are the same 54.**

### The 30, by character

| Category                                             | Count                  |
| ---------------------------------------------------- | ---------------------- |
| Travel — rental, reminder, insurance                 | 3                      |
| Bank card-control alerts                             | 2 threads (7 messages) |
| Financial notices — trade confirmation, credit score | 2                      |
| Tax deadline                                         | 1                      |
| GitHub CI failures                                   | 2                      |
| Georgia Opportunity Ledger weekly digest             | 1                      |
| Semiconductor-vendor software notification           | 1                      |
| Freelance-platform notifications                     | 2                      |
| Marketing, promotional and social                    | 16                     |

**New customer enquiries: zero.** Tenth consecutive run with none.

One line on the Ledger, for completeness and no action: its weekly source digest
for 2026-12-03 to 2026-12-09 arrived on schedule, so that platform's alerting is
running. **Nothing here is written to the Ledger's record and nothing from it is
written here** — separate businesses, separate ledgers, revenue never combined.

The vendor software notification was not read. It is one of thirty and ranked
below every item above; if it carries a licence expiry that blocks bench work,
this run did not find out. Stated so the gap is visible rather than implied.

---

## Still waiting, unchanged

| Item                                                | Age         | Task         |
| --------------------------------------------------- | ----------- | ------------ |
| Mustang enquiry, no reply sent                      | **day 8**   | T-206        |
| Cheque of unestablished origin, unattributed        | since 12-07 | T-315        |
| $500 transfer, **no memo**, character unestablished | since 12-09 | T-331        |
| Front door scheduled off **2026-12-28**             | 17 days     | T-309 / A-37 |

**$2,000 has arrived since 2026-11-30 attached to no job.** Two of the three
inflows in that window carry no usable memo, and the memo field is the only
thing in this record that distinguishes revenue from a transfer. **No part of
that $2,000 is in any revenue figure, and it should not be until a memo or an
invoice says what it was for.**

---

## Approvals

**Twenty packets pending**, unchanged: A-07, A-10, A-17, A-22, A-23, A-24, A-25,
A-26, A-27, A-28, A-29, A-30, A-31, A-32, A-33, A-34, A-35, A-36, A-37, A-38.

Three bear directly on today:

- **A-32** — personal versus business spending. **Blocking in practice this
  afternoon**, not in the abstract: it decides whether the rental and its
  insurance enter a business expense trail.
- **A-19** — withholding figures. Working as designed; four figures withheld
  today and each says where the number is.
- **A-30** — already defeated by arithmetic (T-334), unchanged.

---

## Not available this run

- **Payment systems.** Stripe has no MCP server. PayPal needs the owner's
  re-authorisation. No bank, card-issuer or card-control connector exists, so
  the card's **current** state could not be confirmed against the bank — only
  the last alert it sent. If the card was turned on again after 23:05:52Z
  without an alert, this run would not know.
- **The AI tuning repository**, outside this session's GitHub scope.
- **Public pages.** `allowed_hosts` is empty (T-98 / A-27).

---

## Count

**New leads: 0. New tasks: 7** (T-337 … T-343). **Drafts awaiting approval to
send: 54, none new** — no draft was created or changed in the window, so nothing
is newly waiting on a send decision.

**Needing the owner today, in order:**

1. **Before 15:30** — whether the card presented at the rental desk will work.
   The one card this record saw is off as of last night, and this run cannot see
   its current state.
2. **Before 15:30** — whether this trip is business or personal. The receipting
   obligation starts when the car is collected, and the two answers are
   incompatible.
3. **Before tonight** — the tax form due today.
