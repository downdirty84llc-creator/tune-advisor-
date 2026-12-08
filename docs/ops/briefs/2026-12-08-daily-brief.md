# DD84 daily command brief — 2026-12-08

Run 10:50:37Z–10:53:25Z. **Both read from the clock** (T-116). Routine fired
10:50:29Z against a 10:50Z schedule.

**Connectors reached:** Google Calendar (10:51Z), Shopify (10:51Z, **through the
Admin API — see §3**), GitHub (10:51Z). **Not reached:** Stripe (no MCP server
exists), PayPal (authorisation refused when retried on 12-04), the bank, the
card issuer, the prepaid provider, Square, Melio, Capital on Tap (no connector).

**Class A** — observed, calculated, reported. **Nothing was sent, published,
charged or changed.**

Checkout verified: `HEAD` = `origin/claude/claude-md-docs-cqvhy6` =
**`21fee9a`**, clean, no `src/`, **132 tracked files against the prompt's 28 —
eighty-first run reporting the drift** (A-10).

**Today's intake ran at 10:21Z and is cited, not repeated** (OL-0145). Gmail was
not re-read.

---

## Top three today

1. **Answer the Mustang lead.** **Day five**, and **four days with nothing sent
   from this account.** The reply is written; it needs approval and a price —
   **T-303 at +3 days, T-318 due today, A-21 row 1**
2. **Decide the front door.** **T-309 comes due today** and the subscription
   switches off in **twenty days**, with yesterday's measured number against it
   — **A-37, T-313**
3. **Invoice the $1,049.** **$699 at twenty-two days past due and $350 at
   fifty-five, neither ever invoiced** — **T-185, T-64**

**Then A-30.** It is a publication question that **costs nothing to answer and
now unblocks thirteen rows — the largest single unlock on this board.**

---

## 1. The reads were quiet. The board is not.

**This is the honest shape of today and it is worth separating.**

|                                      | Today                                                       |
| ------------------------------------ | ----------------------------------------------------------- |
| **New findings from the live reads** | **None.** Calendar empty, storefront zero, GitHub unchanged |
| **Rows falling due**                 | **Eleven**, two of them Critical                            |
| **New rows created**                 | **None.** No finding today changed a task                   |

**A quiet set of reads is a real result and it is reported as one.** **What is
not quiet is that eleven things found in the last eight days all come due
today**, and one of them — **T-318** — is the row that records that **nothing
has been sent.**

---

## 2. Appointments

**None.** Google Calendar read live at **10:51Z** for 2026-12-08 through
2026-12-15: **zero events of any type.** Metadata returned with no event list —
**evidence of absence, not a failed read.**

**Eight days forward with no scheduled work. Twelfth consecutive reading.**

---

## 3. Money moved since the last brief

Window: the last brief closed 11:02Z on 2026-12-07 — **under twenty-four
hours.**

| System                                  | In                         | Out                     | Notes                                                                             |
| --------------------------------------- | -------------------------- | ----------------------- | --------------------------------------------------------------------------------- |
| **Bank, person-to-person**              | **Withheld — not revenue** | —                       | **12-07, memo "Gas".** Personal; **A-32 pending** (T-324, OL-0145)                |
| **Shopify**                             | **Zero orders — exact**    | —                       | **Live 10:51Z.** No order created since 2026-12-01                                |
| **Capital on Tap**                      | —                          | **Drafts 2026-12-11**   | **Amount withheld, A-30.** Three days out (T-325)                                 |
| **Card issuer**                         | —                          | **Autopay dated 12-07** | **Whether it drafted is not established** — no confirmation in the window (T-302) |
| Stripe                                  | Not available              | Not available           | No MCP server exists                                                              |
| PayPal                                  | Not available              | Not available           | Authorisation refused on 12-04                                                    |
| Bank balance / prepaid / Square / Melio | Not available              | **Withheld, A-19**      | No connector                                                                      |

**The one new money fact in the window is a transfer that is not revenue.** Its
memo reads "Gas"; the $600, $550 and $350 of the previous week were published
**because theirs read "Tune"**. **The memo field has been carrying that
distinction for three weeks and yesterday it pointed the other way for the first
time** (T-324).

**Two outflows and two different kinds of unknown:** the 12-11 draft's amount is
**withheld under A-30** — read and not published — while **whether the 12-07
autopay actually drafted is genuinely unknown**, because no confirmation reached
the inbox. **Those are not the same statement and the table keeps them apart.**

### The instrument, again

**`run-analytics-query` was unavailable for a second run**, so the **orders
resource was read directly through the Admin API**: zero orders since
2026-12-01, `hasNextPage` false. **That counts orders rather than summarising
them**, and it agrees with every read since 11-30. **The cost is the same as
yesterday's: sessions, conversion and product-level figures were not read at
all.**

---

## 4. Needs a decision from you — nineteen packets

| Packet                                   | Decision                                               | Open rows naming it |
| ---------------------------------------- | ------------------------------------------------------ | ------------------- |
| **A-30**                                 | May vendor and lender outflow amounts be published?    | **13 — up from 12** |
| **A-25**                                 | Whose account is the business's? **Four candidates**   | **12**              |
| **A-31**                                 | What happens to the 54 unsent drafts?                  | **5**               |
| **A-17**, **A-32**                       | A-17 is **60 days pending**                            | **4 each**          |
| A-28, A-29                               | —                                                      | 3 each              |
| **A-37**                                 | **The front door — twenty days**                       | 2                   |
| A-22                                     | **Premise recorded false — close it, don't answer it** | 2                   |
| A-27, A-33, A-10                         | —                                                      | 2 each              |
| A-07, A-23, A-24, A-26, A-34, A-35, A-36 | —                                                      | 1 each              |

**A-30 is now the most-gating packet on the board at thirteen rows**, and it
rose because yesterday's 12-11 draft had to be recorded with its amount
withheld. **It is a publication question, not a spending one: answering it costs
nothing and releases thirteen rows**, including **T-310**, the front door's
per-cycle cost, **which comes due today.**

**And A-21, which is not pending and still costs the most.** Recorded
**Approved, row 1 held**; **twelve open rows name it**, and **row 1 is the price
the Mustang lead cannot be quoted without.**

**Seventeen of the nineteen are decidable today.** A-10 cannot be answered from
inside a session; A-22's premise is recorded false.

---

## 5. Overdue, and eleven rows due today

| Row       | Title                                                | Days past due | What unblocks it               |
| --------- | ---------------------------------------------------- | ------------- | ------------------------------ |
| **T-11**  | Stripe products and prices                           | **110**       | **Nothing — A-05 is approved** |
| **T-13**  | Legal review of the ten documents                    | **103**       | **Nothing — A-06 is approved** |
| **T-64**  | The $350 job, seventh revision unacknowledged        | **55**        | **A-21 row 1**                 |
| **T-185** | **$699 of priced work never invoiced**               | **22**        | An invoice                     |
| T-277     | Ram follow-up, written 11-30                         | **7**         | Approval to send               |
| T-278     | Colbert letter — **its deadline passed 12-04**       | **7**         | Approval to send               |
| T-273     | $600 on 11-30 — the job is in no row                 | **6**         | One look at the payer          |
| T-289     | **Business account below zero**, collection language | **5**         | Opening the alert              |
| **T-303** | **The Mustang lead**                                 | **3**         | **Approval and a price**       |
| **T-304** | The deceleration-tune policy                         | **1**         | **A-36**                       |

**Due today, all eleven:**

| Row       | Priority     | What it needs                                                |
| --------- | ------------ | ------------------------------------------------------------ |
| **T-309** | **Critical** | **The front door decision — A-37**                           |
| **T-318** | **Critical** | **Approval to send the reply that already exists**           |
| T-310     | High         | **A-30** — then the cost line can be written                 |
| T-312     | High         | The registry's revenue row still ends 2026-10-29             |
| T-315     | High         | **What was the cheque?**                                     |
| T-307     | High         | **A-25** — four candidate accounts                           |
| T-308     | High         | Verification that the no-reply form is the mechanism         |
| T-294     | High         | The SBA-funded advisory route                                |
| T-300     | High         | Hosted projects restored 12-03 — confirm capacity            |
| T-295     | Normal       | The lender-solicitation pattern (**a third arrived 12-07**)  |
| T-288     | Normal       | **The three stale pull requests — verified unchanged today** |

### The shape of the board

| Measure               | Count   | Share |
| --------------------- | ------- | ----- |
| Open                  | **287** | —     |
| **Past due**          | **249** | 87%   |
| **Critical and open** | **56**  | —     |
| Done                  | 30      | —     |

**Past due rose ten yesterday and the share is at its highest in seven runs.**
The series: **85%, 85%, 84%, 86%, 85%, 87%** on counts **228, 228, 239, 239,
239, 249.** **The count sat on 239 for three runs, then 2026-12-07's eleven due
rows came and went undelivered.** **Today's eleven are the next ten points.**

---

## 6. Customer risk — four customers, no invoice between them

| Row                   | State                                                      | Priced?                  | Invoiced?   |
| --------------------- | ---------------------------------------------------------- | ------------------------ | ----------- |
| **T-303 / T-318**     | **Lead on day five; reply written 12-04, nothing sent**    | **No** — A-21 row 1      | n/a         |
| **T-64 / T-221**      | Delivered, 7 revisions, **+55 days**                       | **$350, A-21 approved**  | **No**      |
| **T-185**             | **$699 of priced work, no receivable exists, +22 days**    | Yes                      | **No**      |
| **T-296 / T-297**     | **$900 received 12-02** — one payment matches $350 exactly | Unknown                  | **Unknown** |
| **T-273**             | **$600 received 11-30** — the job is in no row             | Unknown                  | **Unknown** |
| T-277 / T-223 / T-255 | Ram chase written 11-30, **unsent on day eight**           | **No** — A-21 row 1      | **No**      |
| T-206 / T-224         | Silverado — delivered 11-20 and 11-21                      | **No** — A-21 row 1      | **No**      |
| **T-304**             | **Held pending A-36 — now one day past due**               | Not priceable until A-36 | No          |
| T-37                  | C10 — priced, nothing delivered                            | $349 / $149              | No          |

**Five days is the number that matters.** A qualified buyer wrote on 2026-12-03,
**the reply has existed since 12-04**, and **two independent instruments agree
nothing has been sent since** — `in:sent` returned zero, and the `SENT` label's
exact thread count has not moved (OL-0145). **Approval to send, a price, and
permission to text: all three are the owner's.**

**T-297 is still the cheapest entry on this table:** one 12-02 payment is
exactly T-64's approved price, **and one look at the payer's name settles it.**

---

## 7. Watching

**The front door switches off in twenty days** (A-37, T-309, **due today**).
Yesterday's intake gave it a number: **153 profile views produced 4 website
visits and 1 call in November**, and **the site is where those visits land**
(T-313, due tomorrow).

**The 12-11 draft is three days out** (T-325) and **draws from the same account
the 12-06 cheque credited into** (T-315, due today).

**The three stale pull requests are unchanged, verified live at 10:51Z** — #5
draft, #4, #1, last touched in August and September (T-288, **due today**) — and
**zero workflow runs on this branch**, so nothing is failing here because there
is no CI. **The third repository remains deliberately unopened** (T-298).

---

## 8. Is this a quiet day?

**The reads are quiet and the board is not, and conflating the two would be the
mistake.**

**Nothing new was found today.** The calendar is empty for the twelfth reading,
the storefront has no order since 2026-12-01, the pull requests have not moved
since September. **That is a real result and it is stated as one.**

**What is not quiet: eleven rows fall due today, two of them Critical. A buyer
has waited five days for a reply that is written. An outflow drafts in three
days. The front door switches off in twenty. And the largest unlock on the board
is a publication question that costs nothing to answer.**

**Nothing here is waiting on research.**

---

## 9. Decisions the owner needs

1. **T-303 / T-318** — approve the reply **and give it a price.** **Day five.**
2. **A-37 / T-309** — the front door. **Due today, twenty days left.**
3. **A-30** — **thirteen rows, costs nothing**, and it releases T-310 today.
4. **T-185 and T-64** — **$1,049 of priced work with no invoice**, at +22 and
   +55 days.
5. **T-315** — **what was the cheque?** Due today.
6. **A-36 / T-304** — the emissions-boundary policy, **now one day past due**
   with a customer's job held on it.
7. **A-25 / T-307** — four candidate accounts, due today.
8. **T-324** — confirm the "Gas" transfer is personal so it stays out of every
   revenue figure.
9. **T-11 and T-13** — approved in August, **110 and 103 days past due**, both
   still Blocked.
10. **T-288** — three stale pull requests, due today, **unchanged since
    September.**

---

## 10. Not checked this run

- **Stripe, PayPal, the bank, the card issuer, the prepaid provider, Square,
  Melio, Capital on Tap** — no connector or refused authorisation. **Every money
  figure except Shopify's zero was read from a mail body.**
- **Gmail** — not re-read; today's intake read it at 10:21Z (OL-0145).
- **Shopify analytics** — **`run-analytics-query` unavailable for a second
  run.** Orders were read directly; **sessions, conversion and product-level
  figures were not read at all.**
- **Whether the 12-07 autopay drafted** — **not established.**
- **The cheque's character** — **still not established**, five days on (T-315).
- **Unpaid invoices** — **not checked**, because no invoicing system is
  reachable. **Not "there are none".**
- **The two Business Profile dashboards** — not opened; yesterday's figures came
  from the mailed reports (T-313).
- **`downdirty84-ai-tuning`** — **deliberately not opened.** Out of this
  session's GitHub scope.
- **The dropship storefront** (T-299) and **the Shopify Balance statements**
  (T-307) — not opened.
- **Supabase** — no tool called.
- **The customer count** — `ventures.md` records three, verified 2026-08-03,
  **127 days old**, against four people who have paid or asked to pay inside
  nine days.
