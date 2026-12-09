# DD84 daily command brief — 2026-12-09

Run 10:50:44Z–10:53:36Z. **Both read from the clock** (T-116). Routine fired
10:50:33Z against a 10:50Z schedule.

**Connectors reached:** Google Calendar (10:51Z), Shopify (10:51Z, **through the
Admin API — third run running, see §3**), GitHub (10:51Z). **Not reached:**
Stripe (no MCP server exists), PayPal (authorisation refused when retried on
12-04), the bank, the card issuer, the prepaid provider, Square, Melio, Capital
on Tap (no connector).

**Class A** — observed, calculated, reported. **Nothing was sent, published,
charged or changed.**

Checkout verified: `HEAD` = `origin/claude/claude-md-docs-cqvhy6` =
**`4710277`**, clean, no `src/`, **134 tracked files against the prompt's 28 —
eighty-third run reporting the drift** (A-10).

**Today's intake ran at 10:21Z and is cited, not repeated** (OL-0147). Gmail was
not re-read.

---

## Top three today

1. **The ads-platform date is today.** **Third-party data access on an ads
   platform goes default-on 2026-12-09, this record has named that date in four
   briefs since 2026-11-25, and the row is still unanswered** — **T-250**
2. **Answer the Mustang lead.** **Day six**, and **five days with nothing
   sent.** The reply is written; it needs approval and a price — **T-303 at +4,
   T-318 at +1, A-21 row 1**
3. **Decide the front door** — **T-309, overdue since yesterday, nineteen days
   to the switch-off** — and **the same vendor's app is now asking for wider
   access** (T-330, A-37)

**The ads date is first on deadline alone, not on value.** The lead is worth
more and its deadline already slipped four days; **today is the only day on
which something changes state whether or not anybody acts.**

---

## 1. A date this record watched for fourteen days arrived unanswered

**T-250 was raised on 2026-11-25** from a platform notice: **third-party access
on an ads platform goes default-on 2026-12-09.** Class G — a settings decision,
and **the owner's.**

**It was named with that date in the briefs of 11-25, 11-27, 12-01 and in
OL-0147's predecessor list.** **Fourteen days of notice. The row is Awaiting
Owner today.**

**What changed today is the shape of the decision, not the decision.** Until
today it was _prevent_; from today it is _reverse_. **The row has been retitled
and raised to High to say so**, and **it asserts nothing about the platform's
actual state**, because that cannot be verified from here: **no page can be
fetched** (T-98, A-27) **and no ads connector was queried this run.**

**T-292 is also due today and carries the same shape** — a payment-rail terms
change on 2027-01-06 where **inaction is acceptance, not deferral.** **Two of
today's four due rows are rows where doing nothing is a decision**, and that is
worth saying once plainly.

---

## 2. Appointments

**None.** Google Calendar read live at **10:51Z** for 2026-12-09 through
2026-12-16: **zero events of any type.** Metadata returned with no event list —
**evidence of absence, not a failed read.**

**Eight days forward with no scheduled work. Thirteenth consecutive reading.**

---

## 3. Money moved since the last brief

Window: the last brief closed 10:53Z on 2026-12-08 — **under twenty-four
hours.**

| System                                  | In                      | Out                    | Notes                                                              |
| --------------------------------------- | ----------------------- | ---------------------- | ------------------------------------------------------------------ |
| **Card issuer**                         | —                       | **Drafted 2026-12-07** | **Confirmed today by the servicer.** Amount withheld, A-30 (T-302) |
| **Capital on Tap**                      | —                       | **Drafts 2026-12-11**  | **Amount withheld, A-30.** Two days out (T-325)                    |
| **Shopify**                             | **Zero orders — exact** | —                      | **Live 10:51Z.** No order created since 2026-12-01                 |
| Bank, person-to-person                  | **Nothing new**         | —                      | Today's intake read the inbox to 10:21Z (OL-0147)                  |
| Stripe                                  | Not available           | Not available          | No MCP server exists                                               |
| PayPal                                  | Not available           | Not available          | Authorisation refused on 12-04                                     |
| Bank balance / prepaid / Square / Melio | Not available           | **Withheld, A-19**     | No connector                                                       |

**One line of yesterday's table is now resolved.** Yesterday this brief recorded
that **whether the 12-07 autopay drafted was genuinely unknown**; **the
servicer's own confirmation arrived and today's intake read it** (OL-0147).
**T-302 closed on that evidence** — the event completed, so the row is spent.

**Of four dated outflows, three are resolved and one is ahead:** the
print-on-demand renewal went through 12-04, **the card autopay on 12-07**, the
**Capital on Tap draft on 2026-12-11 — two days out**, and the front-door
cancellation on 12-28.

### The instrument, third run running

**`run-analytics-query` has been unavailable for three consecutive runs.** The
**orders resource was read directly through the Admin API** again: zero orders
since 2026-12-01, `hasNextPage` false. **That counts orders rather than
summarising them, and it agrees with every read since 11-30.** **The cost has
been the same each time and is restated rather than dropped: sessions,
conversion and product-level figures were not read at all.**

---

## 4. Needs a decision from you — twenty packets

| Packet                                   | Decision                                                | Open rows naming it |
| ---------------------------------------- | ------------------------------------------------------- | ------------------- |
| **A-30**                                 | May vendor and lender outflow amounts be published?     | **13**              |
| **A-21** _(not pending — row 1 held)_    | **The price the Mustang lead cannot be quoted without** | **12**              |
| **A-25**                                 | Whose account is the business's? **Four candidates**    | **12**              |
| **A-31**                                 | What happens to the 54 unsent drafts?                   | **5**               |
| **A-17**, **A-32**                       | A-17 is **61 days pending**                             | 4 each              |
| A-28, A-29                               | —                                                       | 3 each              |
| **A-37**                                 | **The front door — nineteen days**                      | 2                   |
| A-22                                     | **Premise recorded false — close it, don't answer it**  | 2                   |
| A-27, A-33, A-10                         | —                                                       | 2 each              |
| **A-38**                                 | **Where the leak gate lives** — raised this morning     | 1                   |
| A-07, A-23, A-24, A-26, A-34, A-35, A-36 | —                                                       | 1 each              |

**A-38 is new and is the first packet about this session's own controls rather
than the business.** The container was replaced overnight and **took the leak
gate with it**; it was rebuilt before anything was written, **and the rebuild
produced a false positive the original never did** (OL-0147). **The packet
cannot be answered by committing the gate, because this repository is public and
the gate is a list of what DD84 treats as sensitive.**

**Eighteen of the twenty are decidable today.** A-10 cannot be answered from
inside a session; A-22's premise is recorded false.

---

## 5. Overdue, and four rows due today

| Row       | Title                                                | Days past due | What unblocks it               |
| --------- | ---------------------------------------------------- | ------------- | ------------------------------ |
| **T-11**  | Stripe products and prices                           | **111**       | **Nothing — A-05 is approved** |
| **T-13**  | Legal review of the ten documents                    | **104**       | **Nothing — A-06 is approved** |
| **T-64**  | The $350 job, seventh revision unacknowledged        | **56**        | **A-21 row 1**                 |
| **T-185** | **$699 of priced work never invoiced**               | **23**        | An invoice                     |
| T-277     | Ram follow-up, written 11-30                         | **8**         | Approval to send               |
| T-278     | Colbert letter — **deadline passed 12-04**           | **8**         | Approval to send               |
| T-273     | $600 on 11-30 — the job is in no row                 | **7**         | One look at the payer          |
| T-289     | **Business account below zero**, collection language | **6**         | Opening the alert              |
| **T-303** | **The Mustang lead**                                 | **4**         | **Approval and a price**       |
| **T-304** | The deceleration-tune policy                         | **2**         | **A-36**                       |
| **T-309** | **The front door**                                   | **1**         | **A-37**                       |
| **T-315** | What was the cheque?                                 | **1**         | One answer                     |
| **T-318** | **Nothing sent**                                     | **1**         | **Approval to send**           |

**Due today — four rows, and two of them are "inaction is acceptance":**

| Row       | Priority     | What it needs                                                  |
| --------- | ------------ | -------------------------------------------------------------- |
| **T-250** | **High**     | **The ads-platform access decision — the date is today**       |
| **T-292** | High         | The payment-rail terms change, effective 2027-01-06            |
| **T-313** | **Critical** | **The two Business Profiles** — one look at each website field |
| T-311     | High         | The registry's re-verification position                        |

### The shape of the board

| Measure               | Count   | Share |
| --------------------- | ------- | ----- |
| Open                  | **290** | —     |
| **Past due**          | **259** | 89%   |
| **Critical and open** | **56**  | —     |
| Done                  | 30      | —     |

**Past due has risen on each of the last three runs and the share with it:**
**85%, 84%, 86%, 85%, 87%, 89%** on counts **228, 239, 239, 239, 249, 259.**
**Nothing has been delivered in any of the three.** **Critical and open has held
at 56 for three days**, which is the one number that has stopped moving.

---

## 6. Customer risk — four customers, no invoice between them

| Row                   | State                                                   | Priced?                  | Invoiced?   |
| --------------------- | ------------------------------------------------------- | ------------------------ | ----------- |
| **T-303 / T-318**     | **Lead on day six; reply written 12-04, nothing sent**  | **No** — A-21 row 1      | n/a         |
| **T-64 / T-221**      | Delivered, 7 revisions, **+56 days**                    | **$350, A-21 approved**  | **No**      |
| **T-185**             | **$699 of priced work, no receivable exists, +23 days** | Yes                      | **No**      |
| **T-296 / T-297**     | **$900 received 12-02** — one matches $350 exactly      | Unknown                  | **Unknown** |
| **T-273**             | **$600 received 11-30** — the job is in no row          | Unknown                  | **Unknown** |
| T-277 / T-223 / T-255 | Ram chase written 11-30, **unsent on day nine**         | **No** — A-21 row 1      | **No**      |
| T-206 / T-224         | Silverado — delivered 11-20 and 11-21                   | **No** — A-21 row 1      | **No**      |
| **T-304**             | **Held pending A-36 — two days past due**               | Not priceable until A-36 | No          |
| T-37                  | C10 — priced, nothing delivered                         | $349 / $149              | No          |

**Six days, and the count of corroborations is now three.** A qualified buyer
wrote 2026-12-03; **the reply has existed since 12-04**; `in:sent` has returned
zero five days running and **the `SENT` label's exact thread count has not moved
across three readings** (OL-0147). **Approval to send, a price, and permission
to text — all three are the owner's.**

**T-331, raised this morning, sits oddly against this table:** **Google is
prompting for customer reviews**, and **DD84 has three paying customers on the
record, no testimonial library, and four people who have paid or asked to pay in
ten days.** **The prompt is an opportunity and also the exact place where
inventing one would be disqualifying.**

---

## 7. Watching

**The front door switches off in nineteen days** (A-37, T-309, **+1 day**), and
**that vendor's GitHub App is asking to widen its access to this account**
(T-330, raised this morning). **Ignoring the request keeps the current
permissions, so doing nothing is safe** — and the recommendation is to ignore it
until A-37 is answered.

**The `dd84-ai-tuning` database is scheduled to pause for dormancy** (T-329).
**No date was given and nothing is lost today**; the one-year revival window is
what makes it a decision rather than a notice.

**The three stale pull requests are unchanged, verified live at 10:51Z** — #5
draft, #4, #1, untouched since August and September — and **zero workflow runs
on this branch.** **The third repository remains deliberately unopened**
(T-298), **even though T-329 and T-330 both touch it.**

---

## 8. Is this a quiet day?

**The reads were quiet for a second day. The calendar is empty for the
thirteenth reading, the storefront has no order since 2026-12-01, the pull
requests have not moved since September. That is a real result.**

**What is not quiet is that today is a date.** **An access default flips today
after fourteen days of notice. A buyer has waited six days for a reply that is
written. An outflow drafts in two days. The front door goes in nineteen. And 259
of 290 open rows are past due.**

**Nothing here is waiting on research.**

---

## 9. Decisions the owner needs

1. **T-250** — **the ads-platform access decision. The date is today**, and from
   today the question is reversal rather than prevention.
2. **T-303 / T-318** — approve the reply **and give it a price.** **Day six.**
3. **A-37 / T-309 / T-330** — the front door, and whether that vendor's app gets
   wider access. **Ignoring the app request is safe.**
4. **T-313** — **two Business Profiles**, due today. One look at each website
   field.
5. **A-30** — **thirteen rows, costs nothing to answer.**
6. **T-185 and T-64** — **$1,049 of priced work with no invoice**, at +23 and
   +56 days.
7. **T-292** — the payment-rail terms change. **Inaction is acceptance.**
8. **A-36 / T-304** — **two days past due**, a customer's job held on it.
9. **A-38** — where the leak gate lives. **It was absent this morning.**
10. **T-11 and T-13** — approved in August, **111 and 104 days past due**, both
    still Blocked.

---

## 10. Not checked this run

- **Stripe, PayPal, the bank, the card issuer, the prepaid provider, Square,
  Melio, Capital on Tap** — no connector or refused authorisation. **Every money
  figure except Shopify's zero was read from a mail body.**
- **Gmail** — not re-read; today's intake read it at 10:21Z (OL-0147).
- **Shopify analytics** — **`run-analytics-query` unavailable for a third run.**
  Orders were read directly; **sessions, conversion and product-level figures
  were not read at all.**
- **Whether the ads-platform default has actually flipped** — **not
  established.** No page can be fetched (T-98) and **no ads connector was
  queried.** §1 asserts only that the date arrived and the row is unanswered.
- **The ads platform's own settings** — **not opened.** Changing them is Class G
  and reading them is not possible from here.
- **The `dd84-ai-tuning` project's real state** — **not queried.** No Supabase
  tool was called this run either.
- **Which permissions the GitHub App requests** — **not established**; behind a
  link, and no link was followed.
- **Unpaid invoices** — **not checked**, because no invoicing system is
  reachable. **Not "there are none".**
- **The two Business Profile dashboards** — not opened (T-313, T-331).
- **`downdirty84-ai-tuning`** — **deliberately not opened.** Out of this
  session's GitHub scope.
- **Supabase** — no tool called.
- **The customer count** — `ventures.md` records three, verified 2026-08-03,
  **128 days old**, against four people who have paid or asked to pay inside ten
  days.
