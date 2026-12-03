# DD84 daily command brief — 2026-12-03

Run 10:51:31Z–11:04:12Z. **Both read from the clock** (T-116). Routine fired
10:51:17Z against a 10:50Z schedule.

**Connectors reached:** Google Calendar (10:52Z), Shopify (10:52Z), GitHub
(10:51Z). **Not reached:** Stripe (no MCP server exists), PayPal (authorisation
expired), the bank, card issuer, prepaid provider, Square, Melio, Capital on Tap
(no connector).

**Class A** — observed, calculated, reported. **Nothing was sent, published,
charged or changed.**

Checkout verified: `HEAD` = `origin/claude/claude-md-docs-cqvhy6` =
**`eb75dbf`**, clean, no `src/`, **124 tracked files against the prompt's 28 —
seventy-third run reporting the drift** (A-10).

**A worker restart landed at about 10:53Z**, after the live reads and before any
writing. **The checkout was re-verified at 11:02:21Z and was unchanged.**

**Today's intake ran at 10:21Z and is not repeated here** (OL-0137). Gmail was
not re-read.

---

## Top three today

1. **Send the Colbert letter.** It asks a city hall for a reply **tomorrow** and
   has never been sent — **T-278**
2. **Attribute the three payments.** **$1,500 across 11-30 and 12-02**, none in
   any row, and one matches an approved price exactly — **T-296, T-297, T-273,
   T-88**
3. **Open the balance alert, and look at 2026-12-07.** The account read below
   zero with collection language, and an autopay falls in four days — **T-289,
   T-302**

**Then the Ram follow-up** (T-277) — written 11-30, **still unsent on day
three**, two days past due.

---

## 1. The finding: the storefront read zero on the day $900 arrived

**Shopify, live 10:52Z:**

| Day            | Sales    | Orders | Customers | Items |
| -------------- | -------- | ------ | --------- | ----- |
| 2026-12-01     | Zero     | 0      | 0         | 0     |
| **2026-12-02** | **Zero** | **0**  | **0**     | **0** |
| 2026-12-03     | Zero     | 0      | 0         | 0     |

**On 2026-12-02 this business received $900 in two tune payments 31 minutes
apart** (OL-0137). **The storefront reports that day as zero on every measure,
and it is correct.**

**Every previous brief has reported these zeros as a fact about trading. They
are not.** They are a fact about instrumentation. **The same business, the same
day, measured by two instruments: one says $900, the other says nothing, and
neither is wrong.**

**$1,500 has arrived in four days — 43% of the all-time revenue figure in
`ventures.md`, which was verified 123 days ago — and no connected system has
seen a cent of it.** T-274 records the defect; **today is the first time the
zero and the money share a date.**

---

## 2. Appointments

**None.** Google Calendar read live at **10:52Z** for 2026-12-03 through
2026-12-11: **zero events of any type.** The call returned the primary
calendar's metadata and no event list — evidence of absence, not a failed read.

**Eight days forward with no scheduled work. Ninth consecutive reading.**

**Worth one line against §1:** three customers paid for tuning in four days and
**not one appointment was booked for any of it.** Whatever the delivery process
is, it does not touch this calendar.

---

## 3. Money moved since the last brief

| System                                  | In               | Out                | Notes                                                                                                   |
| --------------------------------------- | ---------------- | ------------------ | ------------------------------------------------------------------------------------------------------- |
| **Bank, person-to-person transfer**     | **$900**         | —                  | **2026-12-02, two payments, both memoed "Tune"** (OL-0137). Read from mail; no connector                |
| **Shopify**                             | **Zero — exact** | —                  | Live 10:52Z, three days (§1)                                                                            |
| **Tooling vendor**                      | —                | **8 credits**      | Two orders 12-02, both completed. **Totals withheld under A-30**; unit price is T-94's published $49.99 |
| **Card issuer**                         | —                | **Autopay 12-07**  | **Amount withheld, A-19.** Statement-balance option                                                     |
| Stripe                                  | Not available    | Not available      | No MCP server exists                                                                                    |
| PayPal                                  | Not available    | Not available      | Authorisation expired                                                                                   |
| Bank balance / prepaid / Square / Melio | Not available    | **Withheld, A-19** | No connector                                                                                            |

**Ten tooling credits in four days against $1,500 in.** **Both sides of that
ratio now sit inside one week for the first time** — and it belongs in a cash
review, not in an arithmetic line here, because the credit totals are withheld
while A-30 is open.

---

## 4. Needs a decision from you — seventeen packets

| Packet                       | Decision                                            | Rows gated          |
| ---------------------------- | --------------------------------------------------- | ------------------- |
| **A-30**                     | May vendor and lender outflow amounts be published? | **11 — up from 10** |
| **A-21**                     | Pricing — **row 1 held since October**              | **10**              |
| **A-25**                     | Whose account is the business's?                    | **10**              |
| **A-31**                     | What happens to the 54 unsent drafts?               | **5**               |
| A-28, A-29, A-32             | —                                                   | 3 each              |
| A-17                         | Third-party details — **across a 12-06 deadline**   | 2                   |
| A-22                         | **Premise recorded false — close, don't answer**    | 2                   |
| A-27, A-33, A-10             | —                                                   | 2 each              |
| A-07, A-23, A-24, A-34, A-35 | —                                                   | 1 each              |

**A-30 rose to 11** — the eighth tooling purchase this week landed behind it.
**It is now the most-gating packet on the board**, and it is a publication
question, not a spending one: **answering it costs nothing and unblocks eleven
rows.**

**A-21 row 1 is the one that costs money.** Three jobs are delivered, **three
customers have now paid without an invoice being raised**, and the pricing
decision has been held since October.

**Fifteen of the seventeen are decidable today**; A-10 cannot be answered from
inside a session and A-22's premise is recorded false.

---

## 5. Overdue, and a due-date pile-up

| Measure               | Count   | Share           |
| --------------------- | ------- | --------------- |
| Open                  | 263     | —               |
| **Past due**          | **225** | **86%**         |
| **Critical and open** | **51**  | —               |
| **Done**              | **30**  | moved yesterday |

**Falling due in the next six days:**

| Date           | Rows  | Of which Critical |
| -------------- | ----- | ----------------- |
| **Today**      | **3** | **1** (T-289)     |
| **2026-12-04** | **8** | **1** (T-296)     |
| 2026-12-05     | 1     | —                 |
| 2026-12-06     | 1     | —                 |
| **2026-12-07** | **9** | —                 |
| 2026-12-08     | 4     | —                 |

**Twenty-six rows fall due inside six days**, and **almost all of them were
created in the last four days by the intakes that found them.** The pile-up is
not inherited backlog; it is this week's findings coming due at once.

**Past due has turned upward: 90%, 88%, 85%, 84%, 84%, 86% across six runs,
while the count went 207, 206, 211, 211, 217, 225.** **The four-run fall was
dilution by new rows with future dates; the dilution is spent.**

### Approval given, nothing done

| Row      | Approval          | Past due      |
| -------- | ----------------- | ------------- |
| **T-11** | **A-05 approved** | **+105 days** |
| **T-13** | **A-06 approved** | **+98 days**  |
| T-64     | A-21 approved     | **+50 days**  |

**T-64 is the one to look at today**, because §6 connects it to money that has
already arrived.

---

## 6. Customer risk — three paid, none invoiced

| Row                       | State                                                                                                    | Priced?                 | Invoiced?   |
| ------------------------- | -------------------------------------------------------------------------------------------------------- | ----------------------- | ----------- |
| **T-64**                  | Delivered, 7 revisions, **+50 days** — **and one of yesterday's payments is exactly its approved price** | **$350, A-21 approved** | **No**      |
| **T-296 / T-297**         | **$550 and $350 received 12-02**                                                                         | Unknown                 | **Unknown** |
| **T-273**                 | **$600 received 11-30** — the job is in no row                                                           | Unknown                 | **Unknown** |
| **T-277 / T-223 / T-255** | **Chase written 11-30, unsent on day 3**                                                                 | **No** — A-21 row 1     | **No**      |
| T-206 / T-224 (Silverado) | Delivered 11-20 and 11-21 — **and named in a third repository's pull request**                           | **No** — A-21 row 1     | **No**      |
| T-37                      | Priced, nothing delivered                                                                                | $349 / $149             | No          |
| T-285                     | Gig-platform prospect — **silent 3 days**, due today                                                     | **No**                  | —           |

**Three customers paid for tuning in four days and this record cannot name one
of the jobs.** **The cheapest way in is row T-297:** yesterday's $350 matches
T-64's approved price exactly, and **confirming or ruling that out takes one
look at the payer's name**, which this routine will not publish but the owner
can read in a second.

**T-185's $699 of priced work with no invoice is seventeen days past due.**

---

## 7. Watching

**The Colbert letter's own deadline is tomorrow.** It asks for a reply by
2026-12-04 and has sat unsent since Monday. **Sending it today makes the request
same-day; not sending it makes the date meaningless** (T-278, T-276).

**The developer account closes 2026-12-06 — three days** (T-40, T-143, T-262).
The phone half is gated on A-17, now **55 days pending**; the app half cannot be
done in three days. **Letting it close remains a valid answer, and saying so is
a decision, not a default.**

**A third repository's frontend build is failing** across four commits (T-298,
found today). **Out of this session's GitHub scope and deliberately not
opened.** **Three stale pull requests remain open here** on `tune-advisor-`,
unchanged (T-288); **zero workflow runs on this branch — nothing is failing
because there is no CI.**

---

## 8. Is this a quiet day?

**No, and "quiet" has been the wrong word all week.**

**The trading number is zero and the business took $1,500 in four days.** §1 is
the whole story: **this platform has been reporting a measurement as if it were
a market.**

**Three rows fall due today, eight tomorrow, nine on Sunday. Three customers
have paid and none is invoiced. A letter asks for a reply tomorrow and has never
been sent. An account closes in three days. A build fails in a repository this
record learned about this morning.**

**Nothing here is waiting on research.**

---

## 9. Decisions the owner needs

1. **Send the Colbert letter** (T-278). **Its deadline is tomorrow.**
2. **Send the Ram follow-up** (T-277). Written, unsent, day three.
3. **What were the $600, $550 and $350 for?** (T-273, T-296, T-297, T-88).
   **Start with whether the $350 is T-64.**
4. **A-30** — eleven rows, a publication question, costs nothing to answer.
5. **A-21 row 1** — pricing. **Three paid customers and no invoice raised.**
6. **T-289 and T-302** — the balance alert, and the autopay on 12-07.
7. **T-40 / T-143 / T-262** — the account closes in three days.
8. **A-25** — ten rows; the bank labels one account the business's and it is not
   the one the money arrives in.
9. **T-11 and T-13** — approved, 105 and 98 days past due.
10. **T-298** — a third repository with a failing build, and whether this
    platform should know about it at all.

---

## 10. Not checked this run

- **Stripe, PayPal, the bank, the card issuer, the prepaid provider, Square,
  Melio, Capital on Tap** — no connector or expired authorisation. **Every money
  figure except Shopify's zeros was read from a mail body.**
- **Gmail** — not re-read; today's intake read it at 10:21Z and is cited
  (OL-0137).
- **Unpaid invoices** — **not checked**, because no invoicing system is
  reachable. **Not "there are none" — and §6 makes that distinction expensive.**
- **`downdirty84-ai-tuning`** — **deliberately not opened.** Out of this
  session's GitHub scope. The failing job's annotations hold the cause and were
  not read.
- **The dropship storefront** (T-299) — not opened.
- **Whether yesterday's $350 is T-64's payment** — **not established**, and not
  establishable without matching payer identity.
- **The second storefront's Merchant Center** — no connector (T-244).
- **Supabase** — no tool called.
- **The customer count** — `ventures.md` records three, verified 2026-08-03,
  **123 days old**. **Three different people paid for tuning in the last four
  days**, so that figure is an undercount on the record's own evidence.
- **Attachments and links** — none opened or followed.
