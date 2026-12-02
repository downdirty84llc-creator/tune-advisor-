# DD84 inbox intake — 2026-12-02

Run 10:21:34Z–10:27:04Z. **Both read from the clock** (T-116). Routine fired
10:21:13Z against a 10:20Z schedule.

**Class A, drafting only.** Nothing was sent, forwarded or replied to. No label
applied, no thread moved, no mail state changed. **No link was followed and no
attachment downloaded.**

**Window:** since the last intake entry, 2026-12-01T10:21Z (OL-0133). Targeted
queries used `newer_than:2d` for overlap; the general sweep used
`newer_than:1d`. **Accounts scanned:** the business Gmail account. **Not
reached:** the second mail connector (authorisation expired).

**Threads reviewed: 50 from list metadata, 6 read in full** (one of them a
four-message thread). **Actionable: 7. No-action: 43.**

---

## 0. Checkout

`HEAD` = `origin/claude/claude-md-docs-cqvhy6` = **`d7321ef`**, clean, no
`src/`, **121 tracked files against the prompt's 28 — seventieth run reporting
the drift** (A-10).

---

## 1. Urgent — read first

### 1.1 The business account is below zero, two days after DD84 was paid

**Thread `1a231afa2615a71f`, read 10:3xZ today, still UNREAD.** Dated
**2026-12-01T12:58:42Z**, reporting the position as of **2026-12-01 01:57
Eastern**.

**The shape: the available balance on the account the bank itself labels a
business account is below zero.** **The figure is withheld under A-19 — read,
not published.** The account identifier is withheld under §5.

**And the alert carries a debt-collection disclosure**, in the bank's own words:

> "The laws of some states require us to inform you that this communication is
> an attempt to collect a debt and that any information obtained will be used
> for that purpose."

**That is new in this record. A balance alert that is also a collection notice
is a different thing from an overdraft.** T-71 has recorded "the account is
overdrawn" since 2026-10-16 — **47 days** — and this is the first time the bank
has attached that language. **T-289, Critical.**

### 1.2 The money and the overdraft are in different accounts

**This is the finding that bears on A-25, and it comes from the bank's own
labelling rather than from inference.**

| Account                        | What the bank's own messages say                                                                                |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------- |
| The one the **$600 landed in** | Described only as "your account ending in …" in the 11-30 deposit alert — **not labelled business or personal** |
| The one **below zero**         | **"for business account …"** — the bank's words, in the 12-01 alert                                             |

**Both identifiers are withheld.** The sweep also returned **two separate
statement notices**, one per account, both dated today — so there are at least
two accounts at that institution and the statements arrived together.

**A-25 asks "whose account is the business's?" and gates nine rows.** This does
not answer it, because the question is about which account _should_ carry the
business. **But it establishes that the institution already labels one of them
the business account, and that it is not the one DD84's revenue arrived in.**
**T-290.**

### 1.3 Nothing has been sent in over 41 hours, and two live drafts are now past due

**`in:sent` over two days returned exactly one thread — the gig-platform reply
of 2026-11-30T17:11Z.** **No mail has left this account since.**

**54 drafts, verified by paginating to exhaustion with the API's own page
tokens** — 50 on page one, 4 on page two, no further token. **Unchanged from
yesterday**, and the first page came back identical. **So nothing was sent and
nothing new was drafted.**

| Draft                                 | Written           | State                                                                   |
| ------------------------------------- | ----------------- | ----------------------------------------------------------------------- |
| **The Ram follow-up** (T-277)         | 2026-11-30 17:48Z | **Day 2 unsent.** Due date was yesterday — now past due                 |
| **The Colbert zoning letter** (T-278) | 2026-11-30 17:45Z | **Day 2 unsent — and it asks for a reply by 2026-12-04**, two days away |

**The Colbert letter is the sharper one.** It requests a response by Friday from
a city hall that has not received it. **Each day it sits, the date it names
becomes less reasonable to ask for.** Sending is Class C; this routine has not
and will not.

---

## 2. A dated terms change on the payment rail — and inaction is acceptance

**Thread `1a231e98448c405a`, 2026-12-01T14:01Z, UNREAD, flagged important.**

**Stated by the source:**

- "**Stripe's terms apply to your Shopify Payments account.** Stripe is one of
  the payment processors Shopify works with to provide Shopify Payments."
- "Stripe is updating the Stripe Services Agreement. **The updated terms take
  effect on January 6, 2027** (or February 6, 2027, if required by applicable
  law)."
- "**You don't need to take any action. Continued use of, or activity on, your
  Shopify Payments account on or after that date will constitute your acceptance
  of the updated terms.**"

**Two things make this worth a row rather than a line.**

**First, inaction is acceptance.** `CLAUDE.md` puts accepting terms behind an
approval gate, and this routine accepts nothing. **But the owner should know
that here the default is acceptance**, not deferral — the only way not to accept
is to stop using the account.

**Second, it clarifies something this record has been loose about.** The
register treats Stripe as a separate system with no connector. **This message
says Stripe's terms govern the Shopify Payments account** — so at least part of
the Stripe relationship runs _through_ Shopify Payments. **`ventures.md` also
records a standalone Stripe account identifier, so DD84 may have both, and this
intake does not resolve which.** Stated as a clarification needed, not as a
conclusion. **T-292.**

---

## 3. Business credit changed, one day after personal credit did

**Thread `1a2326ea43f52124`, 2026-12-01T16:27Z** (read, not unread).

**Stated by the source:** "Review the latest alerts for Down Dirty 84 Llc …
**Business credit — 2 changes in credit usage**." And: "**Lenders and vendors
often check your business credit to help decide whether to offer funding and on
what terms.**" Updates may take 30–90 days to appear on the reports.

**The amounts and the issuers are visible only on login and are not published.**

**The sequence matters more than either alert.** **Personal credit was flagged
2026-11-29 (T-282); business credit 2026-12-01.** Two days, both axes, **while
three financing routes are open** — SBA 504, the JDA revolving loan, and SSBCI
(T-281) — **all of which plausibly involve a personal guarantee or a business
credit pull.** **T-291.**

---

## 4. An AI vendor's support case has been open 24 days and now waits on the owner

**Thread `1a1b6a1efe01e111`, four messages, newest 2026-12-01T19:27Z, UNREAD,
flagged important.** Vendor and support staff names withheld.

**The sequence, from the thread:**

| Date           | What happened                                                                                                                                                                                                                  |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 2026-11-04     | An assistant **could not publish an organic post to a social platform, despite the user having explicitly approved it**                                                                                                        |
| 2026-11-07     | The vendor replies: "**Custom Rules cannot override built-in safety protections or mandatory approval requirements**", and "approving an individual action does not necessarily authorize all future actions of the same type" |
| 2026-11-08     | The vendor asks for conversation IDs, interface, timestamps and a feedback ID; the owner supplies them                                                                                                                         |
| 2026-11-08     | "Passing the information to our team for further investigation"                                                                                                                                                                |
| **2026-12-01** | **Case transferred to a new agent**, apologising for the delay, asking **whether the issue persists.** "We have not yet confirmed the cause of the denial"                                                                     |

**It is actionable for a plain reason: a vendor asked a direct question
yesterday and it is unread.** **T-293.**

**One note, offered as context and not as a recommendation.** The case concerns
an agent being blocked by a mandatory approval requirement. **This platform's
two agents stop at approval gates by design, and those gates are owner-approved
on the record.** If the owner's preference is for agents to publish without
per-action approval, **that is a decision to take explicitly, through a packet,
rather than something to drift into** — and nothing in this intake changes any
gate.

---

## 5. A free, statewide, non-county-gated resource — and it is the one T-281 asks for

**Thread `1a2323e0f907432d`, 2026-12-01T15:33Z, UNREAD.** A monthly newsletter
from **the state's SBA-funded small-business development centre — a public
university outreach unit with 17 Georgia offices**, funded through a cooperative
agreement with the US Small Business Administration. Named individuals and a
third party's case-study figures are withheld.

**Why this is not filed as marketing.** T-281 recorded SSBCI on 2026-12-01 with
the next action "identify a participating lender through DCA borrower guidance."
**This body exists to do exactly that, at no cost, statewide, with no county
determination required** — which is more than can be said for most of what the
opportunity scan has found in eight weeks.

**Two items in it land squarely on open rows:**

- On financing: "**Strong sales don't always equal strong cash flow. If
  financing is part of your growth plans for 2027, reviewing your cash flow
  alongside existing debt can help you understand how prepared you are to
  borrow.**" **That sentence describes §1.1 and §1.2 exactly** — DD84 was paid
  $600 and its business account is below zero.
- On security: the same university offers **no-cost cybersecurity risk
  reviews**. The security and money cluster is eleven rows, the oldest unread 51
  days.

**Also inside: three paid December webinars, each under forty dollars**, one of
them on year-end bookkeeping. **Named, not recommended — a spend is Class E and
not this routine's to propose.** **T-294.**

---

## 6. New leads

**None.** `category:primary` returned **zero for the second consecutive day**,
and no inbound message in the window was from a prospective customer.

**The gig-platform lead from 11-30 (T-285) is unchanged:** the owner replied in
fourteen minutes and **the prospect has not written back in 41 hours.** Its
requested service is still unknown and still not invented here.

---

## 7. Conflicts found

1. **How this record describes Stripe.** Source A: `ventures.md`, a standalone
   Stripe account identifier. Source B: yesterday's vendor message, saying
   Stripe's terms govern the Shopify Payments account. **Recommended controlling
   source: neither until checked** — they may both be true. **Nothing was
   changed. T-292.**
2. **Which account is the business's.** Source A: the bank labels one account
   "business" — and it is below zero. Source B: DD84's revenue arrived in the
   other one. **Recommended controlling source: the owner's decision, which is
   A-25.** **Nothing was changed. T-290.**

---

## 8. Drafts prepared — NONE, again, and for the same reason

**No new draft was prepared.** Two drafts written by the owner on 11-30 remain
unsent and are now past their due dates (§1.3). **Adding a third to a verified
backlog of 54 would not help**, and the one new thread that genuinely needs a
reply — the vendor support case (§4) — needs facts only the owner has.

---

## 9. Money and security, shape only

- **Two statement notices**, one per account, both today. **Identifiers and all
  figures withheld.**
- **A brokerage statement is ready** and **a stock-price alert fired** —
  personal investment activity, the category pending under **A-32**. No new row.
- **A savings-interest credit** at a neobank — personal, A-32. No new row.
- **Two more debit-card off/on messages** in the existing threads — the
  continuing T-205 pattern.
- **Two unsolicited lender solicitations in two days.** One, from a rebranded
  marketplace lender, is headed "please don't ignore this", offers **up to
  $50,000** on a personal loan, and says "**Apply again**" — **which implies a
  prior application this record does not document.** The other is a loan
  invitation from a different consumer lender. **Both are marketing, not
  notices, and neither is phishing** — the pressure in the subject line is a
  sales tactic. **Recorded because two lenders solicited a business whose
  business account is below zero, and because "apply again" is a fact about
  history. T-295.**

---

## 10. No action, with reason

- **The Play Credit rate correction** — still the same notice as yesterday,
  still unread; rate moves 2027-01-05. Consumer loyalty scheme.
- **A food-delivery order receipt** — personal, A-32.
- **A customer-satisfaction survey from the bank** — no action.
- **A semiconductor vendor's software notification and a motor-control webinar
  reminder** — tooling-adjacent and genuinely in DD84's technical field, but
  neither is actionable. **One of the two arrived with no `toRecipients` header
  at all**, which is unusual and is noted rather than investigated.
- **A promotional mail from the parts vendor whose kit the Ram build uses** —
  marketing, though the vendor is attached to a live job.
- **A pin-board recommendation echoing DD84's own channel name** — confirms that
  channel exists; no action.
- **~37 marketing and consumer threads** — four vehicle-listing digests, three
  wholesale-marketplace mails, two home-improvement retailers, a department
  store twice, a sports league, an eyewear retailer, a streaming service, a
  camera brand, a deals newsletter, an ideas newsletter, two automation and
  social tools, a print-on-demand service, a concealed-carry list, a restaurant
  promotion and a business-retail pulse. **No reply warranted.**
- **The 65 triage-labelled threads** — **count unchanged from yesterday, all
  predating this window. Not re-triaged; stated as skipped rather than reported
  as empty.**

---

## 11. Queries run, and what each returned

| #   | Query                                        | Returned                                                                                   |
| --- | -------------------------------------------- | ------------------------------------------------------------------------------------------ |
| 1   | `category:primary newer_than:2d`             | **ZERO — second consecutive day.** An empty object is zero matches, not an error           |
| 2   | `is:important newer_than:2d`                 | **3** — the vendor support case, the payment-rail terms change, the Play Credit correction |
| 3   | `in:sent newer_than:2d`                      | **1**, and it is from 11-30. **No outbound mail in over 41 hours** (§1.3)                  |
| 4   | `label:[Superhuman]/AI/Respond OR …/Waiting` | **65 — unchanged, all older than the window**                                              |
| 5   | `list_drafts`, paginated to exhaustion       | **54, verified** (§1.3)                                                                    |
| 6   | `newer_than:1d`                              | **60 estimated, 50 returned — a FULL page.** No conclusion drawn from it                   |

**Queries 2 and 6 did all the work again.** The three `is:important` hits
include **both** of today's genuinely dated items, and **query 1 found nothing
for the second day running** — the mailbox's consequential traffic is bank
alerts, vendor notices and terms changes, none of which Gmail files as primary.

---

## 12. Proposed labels (not applied)

Class B, no approved taxonomy, **proposed only**:

- `DD84/Cash-position` → `1a231afa2615a71f`
- `DD84/Terms-change` → `1a231e98448c405a`
- `DD84/Credit` → `1a2326ea43f52124`
- `DD84/Vendor-case` → `1a1b6a1efe01e111`
- `DD84/Funding-resource` → `1a2323e0f907432d`

---

## 13. Not checked this run

- **The second mail connector** — authorisation expired. **Not a substitute
  mailbox; stated as unreached.**
- **Stripe** — no MCP server exists, which is awkward given §2 is a Stripe terms
  change. **The terms themselves were not opened**, only the notice.
- **PayPal** — authorisation expired.
- **Shopify** — **not queried this run.** Yesterday's daily brief read it live
  at 10:51Z and found zero across three days; **re-reading it ninety minutes
  into a new day would not have changed a figure.** Stated as skipped.
- **Google Drive, Google Calendar** — not read. **No draft here offers a time**,
  so the calendar rule was not engaged.
- **The two account statements** — notices seen, **statements not opened**; no
  connector reaches that institution.
- **Whether the $600 job needs an invoice** — still unknown (T-273); the job is
  still not in the register.
- **Every link in every message** — none followed, including two bank login
  links, a debt-related "add money" link, a credit-report login, two lender
  rate-check links, a vendor case link and a survey link.
