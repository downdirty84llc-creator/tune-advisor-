# DD84 daily command brief — 2026-12-07

Run 10:50:43Z–11:02:54Z. **Both read from the clock** (T-116). Routine fired
10:50:31Z against a 10:50Z schedule.

**Connectors reached:** Google Calendar (10:51Z), Shopify (10:55Z, **through the
Admin API — see §3**), GitHub (10:59Z). **Not reached:** Stripe (no MCP server
exists), PayPal (authorisation refused when retried on 12-04), the bank, the
card issuer, the prepaid provider, Square, Melio, Capital on Tap (no connector).

**Class A** — observed, calculated, reported. **Nothing was sent, published,
charged or changed.**

Checkout verified: `HEAD` = `origin/claude/claude-md-docs-cqvhy6` =
**`a91fd96`**, clean, no `src/`, **129 tracked files against the prompt's 28 —
seventy-eighth run reporting the drift** (A-10). **A worker restart landed at
about 10:52Z**, after the calendar read and before any writing; **the checkout
was re-verified at 10:59:56Z and was unchanged.**

**Today's intake ran at 10:21Z and is cited, not repeated** (OL-0142). Gmail was
not re-read.

---

## Top three today

1. **Answer the Mustang lead.** **Day four, and nothing at all has been sent
   from this account in three days.** The reply is written; it needs approval
   and a price — **T-303, T-318, A-21 row 1**
2. **Watch today's two cash events.** **The card autopay falls today and a
   deposited cheque credits today**, into the account that read at or below zero
   on 12-01 — **T-302, T-315, T-289**
3. **Invoice the $1,049.** **$699 at twenty-one days past due and $350 at
   fifty-four, neither ever invoiced** — **T-185, T-64, T-221**

**Then A-37** — the front door is twenty-one days from switching off, and
**today it has a measured number against it**: §1.

---

## 1. What the funnel is worth, now that it has been measured

**Today's intake produced the first top-of-funnel measurement in this record**
(OL-0142). November 2026, across **two live Google Business Profiles**:

| Measure            | Profile A | Profile B | Combined |
| ------------------ | --------- | --------- | -------- |
| Profile views      | 68        | **85**    | **153**  |
| **Website visits** | **4**     | **0**     | **4**    |
| Calls              | **1**     | 0         | **1**    |

**153 views produced 4 website visits and 1 call** — and **the profile with more
views sent nobody to a website at all.**

**That is the number A-37 was missing.** The packet asks whether DD84's front
door survives 2026-12-28. **The site is where those four visits land, and it is
also where the contact form that produced T-303 lives.** **If the subscription
lapses, the measurable channel points at nothing** — and **this platform would
not notice**, because the storefront reads zero whether the site is up or not
(T-274).

**T-313 is the cheap half:** two profiles for one business, names differing only
in capitalisation, **and evidence that they point at two different domains.**
One look at each profile's website field settles it.

---

## 2. Appointments

**None.** Google Calendar read live at **10:51Z** for 2026-12-07 through
2026-12-14: **zero events of any type.** Metadata returned with no event list —
**evidence of absence, not a failed read.**

**Eight days forward with no scheduled work. Eleventh consecutive reading.**

---

## 3. Money moved since the last brief

Window: the last brief closed 10:58Z on 2026-12-04 — **three days including a
weekend.**

| System                                  | In                      | Out                | Notes                                                                |
| --------------------------------------- | ----------------------- | ------------------ | -------------------------------------------------------------------- |
| **Bank — mobile cheque deposit**        | **Withheld, A-19**      | —                  | **Deposited 12-06 19:46Z, credits today.** Character not established |
| **Shopify**                             | **Zero orders — exact** | —                  | **Live 10:55Z.** No order created since 2026-12-01                   |
| **Print-on-demand platform**            | —                       | **Renewed 12-04**  | **Amount never stated in the notice** — unknown, not zero (T-306)    |
| **Card issuer**                         | —                       | **Autopay TODAY**  | **Amount withheld, A-19** (T-302)                                    |
| Stripe                                  | Not available           | Not available      | No MCP server exists                                                 |
| PayPal                                  | Not available           | Not available      | Authorisation refused on 12-04                                       |
| Bank balance / prepaid / Square / Melio | Not available           | **Withheld, A-19** | No connector                                                         |

**The deposit is withheld and the reason matters.** Last week's $600, $550 and
$350 were published **because their memos read "Tune"** — identifiable customer
revenue, which A-13 permits. **This cheque carries no payer and no memo**, so
whether it is revenue is not established and it is treated as an account-level
figure. **One answer from the owner moves it into the revenue line or out of
this brief entirely** (T-315).

**Two cash events land on the same day.** The deposit credits today; **the card
autopay was scheduled for today.** Both into the account that **read at or below
zero on 12-01** (T-289). **Shape only — no figure, and the thread IDs are in
OL-0142.**

### The instrument changed, and the new one is better

**`run-analytics-query` was not available this run.** Instead the **orders
resource itself was read through the Admin API**: zero orders created since
2026-12-01, `hasNextPage` false. **That is a stronger read than the analytics
layer** — it counts orders rather than summarising them — and it agrees with
every analytics read since 11-30. **Recorded because a changed instrument that
is not named looks like a changed result.**

---

## 4. Needs a decision from you — nineteen packets

| Packet                                   | Decision                                               | Open rows naming it |
| ---------------------------------------- | ------------------------------------------------------ | ------------------- |
| **A-25**                                 | Whose account is the business's? **Four candidates**   | **12**              |
| **A-30**                                 | May vendor and lender outflow amounts be published?    | **12**              |
| **A-31**                                 | What happens to the 54 unsent drafts?                  | **5**               |
| A-17, A-28, A-29, A-32                   | A-17 is **59 days pending**                            | 3 each              |
| **A-37**                                 | **The front door — 21 days.** Now has §1's number      | 2                   |
| A-22                                     | **Premise recorded false — close it, don't answer it** | 2                   |
| A-27, A-33, A-10                         | —                                                      | 2 each              |
| A-07, A-23, A-24, A-26, A-34, A-35, A-36 | —                                                      | 1 each              |

**And A-21, which is not pending and is still the one that costs money.** It is
recorded **Approved, row 1 held**, and **twelve open rows now name it** — one
more than Friday, because T-318 was added this morning. **Row 1 is a price.
Holding it is a decision being made again every day since October.**

**Seventeen of the nineteen are decidable today.** A-10 cannot be answered from
inside a session; A-22's premise is recorded false.

---

## 5. Overdue

| Row       | Title                                                | Days past due | What unblocks it                   |
| --------- | ---------------------------------------------------- | ------------- | ---------------------------------- |
| **T-11**  | Stripe products and prices                           | **109**       | **Nothing — A-05 is approved**     |
| **T-13**  | Legal review of the ten documents                    | **102**       | **Nothing — A-06 is approved**     |
| **T-64**  | The $350 job, seventh revision unacknowledged        | **54**        | **A-21 row 1**                     |
| **T-141** | Play trader status                                   | **25**        | **Moved to In Verification today** |
| **T-185** | **$699 of priced work never invoiced**               | **21**        | An invoice                         |
| T-277     | Ram follow-up, written 11-30                         | **6**         | Approval to send                   |
| T-278     | Colbert letter — **its deadline passed on 12-04**    | **6**         | Approval to send                   |
| T-273     | $600 on 11-30 — the job is in no row                 | **5**         | One look at the payer              |
| T-289     | **Business account below zero**, collection language | **4**         | Opening the alert                  |

**T-11 and T-13 are at 109 and 102 days, both Critical, both still Blocked, and
approval was the only thing either ever needed.**

### The shape of the board

| Measure               | Count   | Share |
| --------------------- | ------- | ----- |
| Open                  | **278** | —     |
| **Past due**          | **239** | 86%   |
| **Critical and open** | **56**  | —     |
| Done                  | 30      | —     |

**Past due rose eleven over the weekend** — 228 to 239 — **because a weekend's
due dates arrived and nothing was delivered.** The series across six runs:
**84%, 86%, 85%, 85%, 84%, 86%** on counts **217, 225, 228, 228, 228, 239.**

**Falling due in the next five days:**

| Date           | Rows   | Critical             |
| -------------- | ------ | -------------------- |
| **Today**      | **10** | **1** (T-304)        |
| **2026-12-08** | **11** | **2** (T-309, T-318) |
| 2026-12-09     | 4      | **1** (T-313)        |
| 2026-12-10     | 3      | —                    |
| 2026-12-11     | 1      | —                    |

**Twenty-nine rows inside five days, and almost every one was created in the
last eight days by the runs that found them.**

### One register correction made today

**T-286 closes, superseded by T-309.** It was raised on 12-01 as "an AI
subscription cancels 2026-12-28" and **came due today still describing it as an
unexplained cancellation.** **Friday's cash review established by order number
that it is the same subscription as the front door** (OL-0141), which T-309 and
A-37 now carry. **Two rows for one event, and the duplicate was the one with
today's date on it.**

---

## 6. Customer risk — four customers, no invoice between them

| Row                   | State                                                      | Priced?                  | Invoiced?   |
| --------------------- | ---------------------------------------------------------- | ------------------------ | ----------- |
| **T-303 / T-318**     | **Lead waiting four days; reply written, nothing sent**    | **No** — A-21 row 1      | n/a         |
| **T-64 / T-221**      | Delivered, 7 revisions, **+54 days**                       | **$350, A-21 approved**  | **No**      |
| **T-185**             | **$699 of priced work, no receivable exists, +21 days**    | Yes                      | **No**      |
| **T-296 / T-297**     | **$900 received 12-02** — one payment matches $350 exactly | Unknown                  | **Unknown** |
| **T-273**             | **$600 received 11-30** — the job is in no row             | Unknown                  | **Unknown** |
| T-277 / T-223 / T-255 | Ram chase written 11-30, **unsent on day seven**           | **No** — A-21 row 1      | **No**      |
| T-206 / T-224         | Silverado — delivered 11-20 and 11-21                      | **No** — A-21 row 1      | **No**      |
| **T-304**             | **Returning customer's job held pending A-36** — due today | Not priceable until A-36 | No          |
| T-37                  | C10 — priced, nothing delivered                            | $349 / $149              | No          |

**The week's one clean fact is uncomfortable: a qualified buyer wrote on
2026-12-03 and the business has sent nothing to anyone since.** **The reply has
existed since 12-04.** Three decisions stand between it and the customer, and
**all three are the owner's** — approval to send, a price, and whether a text
message is permitted.

**T-297 is still the cheapest entry:** one of the 12-02 payments is exactly
T-64's approved price, **and one look at the payer's name settles it.**

---

## 7. Watching

**The front door switches off in twenty-one days** (A-37, T-309). **Twenty-one
days is enough time to decide and not much more**, and §1 now says what it is
worth.

**The Play developer account's closure deadline passed on 2026-12-06 with no
closure notice in the window** — **evidence it survived, not confirmation**, and
the trader declaration the owner made on 12-04 is the likely reason (T-314,
T-143). **A third repository's build is still failing and still deliberately not
opened** (T-298). **Three stale pull requests here remain open, unchanged** (#5
draft, #4, #1 — T-288, due tomorrow), and **zero workflow runs on this branch.**

---

## 8. Is this a quiet day?

**No — and the reason is sharper than last week's.**

**Last week the complaint was that nothing could be measured. Today something
can.** 153 profile views, 4 website visits, 1 call, **and a front door
twenty-one days from closing.** **A buyer has been waiting four days for a reply
that is already written.** **Ten rows fall due today and eleven tomorrow.** **An
autopay lands today on an account that read below zero.**

**Nothing on this board is waiting on research.**

---

## 9. Decisions the owner needs

1. **T-303 / T-318** — approve the reply to the Mustang lead **and give it a
   price.** Day four.
2. **T-302 / T-315** — the autopay lands today; the cheque credits today. **What
   was the cheque?**
3. **A-21 row 1** — pricing. **Twelve rows, four customers, $1,500 received, no
   invoice raised.**
4. **T-185** — **$699, twenty-one days, no invoice.** The largest overdue
   receivable.
5. **A-37 / T-309 / T-313** — the front door at twenty-one days, **and the two
   Business Profiles.**
6. **A-36 / T-304** — the emissions-boundary policy. **Due today**, and a
   customer's job is held on it.
7. **A-30** — twelve rows; a publication question that **costs nothing to
   answer.**
8. **A-25** — twelve rows, four candidate accounts.
9. **T-11 and T-13** — approved in August, **109 and 102 days past due.**
10. **T-278** — the Colbert letter: its deadline passed three days ago.

---

## 10. Not checked this run

- **Stripe, PayPal, the bank, the card issuer, the prepaid provider, Square,
  Melio, Capital on Tap** — no connector or refused authorisation. **Every money
  figure except Shopify's zero was read from a mail body.**
- **Gmail** — not re-read; today's intake read it at 10:21Z and is cited
  (OL-0142).
- **Shopify analytics** — **`run-analytics-query` was unavailable this run.**
  The orders resource was read directly instead; **sessions, conversion and
  product-level figures were therefore not read at all.**
- **Unpaid invoices** — **not checked**, because no invoicing system is
  reachable. **Not "there are none"** — §6 makes that distinction expensive.
- **The cheque's character** — **not established.** Withheld, A-19.
- **The two Business Profile dashboards** — not opened; the figures are from the
  mailed reports (T-313).
- **Whether the Play account survived 12-06** — **not established.**
- **`downdirty84-ai-tuning`** — **deliberately not opened.** Out of this
  session's GitHub scope.
- **The dropship storefront** (T-299, due today) and **the Shopify Balance
  statements** (T-307) — not opened.
- **Supabase** — no tool called.
- **The customer count** — `ventures.md` records three, verified 2026-08-03,
  **126 days old**, and **four people have now paid or asked to pay inside eight
  days.**
