# DD84 inbox and lead intake — 2026-12-09

Run 10:21:00Z–FINISH_PENDING. **Both read from the clock** (T-116). Routine
fired 10:20:37Z against a weekday 10:20Z schedule.

**Window: since 2026-12-08T10:21Z** (OL-0145) — **twenty-four hours.**

**Class A** — read, triaged and drafted. **Nothing was sent, forwarded or
replied to. No label was applied, no thread moved, no mail state changed. No
link was followed and no attachment downloaded. No Supabase tool was called**
(§1).

Checkout verified: `HEAD` = `origin/claude/claude-md-docs-cqvhy6` =
**`60bd271`**, clean, no `src/`, **133 tracked files against the prompt's 28 —
eighty-second run reporting the drift** (A-10).

**Six queries run, all six reported. 24 threads reviewed from metadata, 3 read
in full. 6 actionable, no new lead, no draft prepared.**

---

## 0. The container was replaced, and it took the leak gate with it

**Before any of this run's findings: the control that keeps this public
repository clean was gone this morning.**

**The leak gate and the named-counterparty list lived only in the session
scratchpad.** The container was replaced overnight — a new scratchpad path, an
empty directory, **and neither file present.**

**Both were rebuilt before anything was written**, from their design rather than
from a copy: **22 pattern classes** drawn from `CLAUDE.md` §5, A-13, A-19, A-30,
A-32 and T-256, plus **163 named literals** this record has decided to withhold.
**The rebuilt gate was smoke-tested first and correctly refused an empty diff.**

**The defect is not that it was lost. The defect is that it could be.** **A
control protecting a public repository survived only in a temporary directory**,
and **a reset would have silently removed it** — the next run would have
committed with no gate and no warning. **T-332, and A-38 asks where it should
live**, because **committing it here would publish the taxonomy of what DD84
treats as sensitive, which is itself a disclosure.**

---

## 1. The AI-tuning project's database is scheduled to be paused

**Thread `1a259bdf36e7c38a`, 2026-12-09T07:39Z, unread.** Supabase writes that
**the project `dd84-ai-tuning` has seen insufficient activity for more than
seven days and is scheduled to be paused.** **Project and organisation
identifiers withheld** (§5).

**Stated by the notice:**

- **It is not paused yet.** It will pause automatically if the inactivity
  continues.
- **No date is given** — "in the near future". **No deadline is established and
  none is assumed.**
- **Once paused it can be unpaused from the dashboard for one year.** **Beyond
  that the data can only be downloaded, not revived.**
- Automatic pausing is prevented by moving to a paid plan. **That is a financial
  act — Class E — and is not done here.**

**Why it matters more than a dormant database usually would:**

- **T-298 records a third repository holding a Windows calibration application,
  with a frontend build failing across five commits.** **Its name matches this
  project's.** **Whether they are one product is not established from this
  notice** and is not asserted — **but if they are, the product nobody is
  working on is about to lose its backend.**
- **T-300 records hosted projects suspended on credits and restored on 12-03.**
  **This is a different mechanism — dormancy, not billing** — and conflating the
  two would hide one of them.
- **The one-year cliff is the part worth acting on.** A pause is reversible; a
  pause left for a year is not.

**No Supabase tool was called.** The intake reads mail and records; **touching a
live system is outside Class A**, and the opportunity scan's standing
prohibition on those tools is honoured here too. **T-329.**

---

## 2. An app from the vendor DD84 may be leaving wants more access

**Thread `1a256487a579cc0d`, 2026-12-08T15:31Z, unread.** GitHub writes that **a
GitHub App installed on DD84's account is requesting updated permissions.** The
app is **the front-door site vendor's connector.** **Installation identifier
withheld.**

**What the notice says plainly, and it matters:** **"You may choose to ignore
this request. If you do, [the app] will retain its current permissions."**
**Doing nothing is safe and changes nothing.**

**Which permissions are being requested is not in the message.** It is behind a
link, and **no link was followed** (Class A).

**The juxtaposition is the finding, and it is a juxtaposition rather than a
cause:** **the same vendor's subscription is scheduled to be cancelled on
2026-12-28** (A-37, T-309, **which came due yesterday**). **An integration from
a vendor DD84 may be leaving is asking to widen its access to a public
repository's account.**

**Recommendation, framed as one: ignore the request until A-37 is answered.** If
the subscription is going, that connector's access wants reviewing rather than
extending. **Granting it is Class G — changing permissions on a live account —
and no agent here will do it; if the owner wants it granted, that needs its own
packet. Declining needs nothing. T-330.**

---

## 3. Yesterday's unknown is answered: the autopay drafted

**Thread `1a2566f51f165c4e`, 2026-12-08T16:14Z, unread.** The card servicer
confirms **a payment applied on 2026-12-07.**

**Yesterday's brief said: "whether the 12-07 autopay actually drafted is
genuinely unknown, because no confirmation reached the inbox" (OL-0146). It has
now reached the inbox.**

**The amount is withheld under A-30**, with A-19 as the account-level backstop;
**the account digits are withheld** (§5). **The date and the fact are
published**, because neither is a figure.

**T-302 closes on this evidence** — the row existed to flag an upcoming charge,
**the charge went through, and the row is spent.** **It closes because the event
completed, not because it was dismissed.**

**Four dated outflows, three now resolved:** the print-on-demand renewal went
through 12-04; **this autopay went through 12-07**; **the Capital on Tap draft
is still ahead, on 2026-12-11 — two days out** (T-325); and the front-door
cancellation stands at 12-28.

---

## 4. Nothing sent, now day five — and the third corroboration

**Query 3 returned zero.** **That is five consecutive days with nothing sent
from this account** (12-04 to 12-09).

**The `SENT` label reads 290 threads and 532 messages for the third consecutive
day — unchanged.** **Two instruments, three readings, one conclusion, and
neither instrument is an estimate.**

- **The Mustang lead is unanswered on day six.** The reply has existed since
  12-04; it needs **approval to send and a price** (T-303, T-318 — **T-318 came
  due yesterday**).
- **The Ram follow-up and the Colbert letter are unsent on day nine.** The reply
  the letter requested was due 12-04 — **five days ago.**

---

## 5. The exact instrument, two days on

| Measure                   | 12-07     | 12-08     | 12-09         |
| ------------------------- | --------- | --------- | ------------- |
| Inbox threads             | 25,138    | 25,195    | **25,241**    |
| Inbox unread              | 22,689    | 22,744    | **22,789**    |
| `[Superhuman]/AI/Respond` | 35 (28 u) | 35 (28 u) | **35 (28 u)** |
| `[Superhuman]/AI/Pitch`   | 90 (77 u) | 90 (77 u) | **90 (77 u)** |
| Drafts                    | 54        | 54        | **54**        |
| Sent threads              | 290       | 290       | **290**       |

**Forty-six more threads in a day, forty-five of them unread.** **The triage
labels have not moved in three days. The drafts have not moved. The sent count
has not moved.** **The only number that changes is the one nobody is acting
on.**

---

## 6. Other mail in the window

- **A cold partnership pitch addressed to DD84 by name**, proposing a jewellery
  collaboration (`1a256c74be5aa1fc`). **Not a tuning enquiry and not a lead.**
  Sender withheld. No action.
- **Google is prompting for customer reviews on one of the two Business
  Profiles** (`1a2592c7371d8b08`) — **the profile T-313 measured at 4 website
  visits and 1 call in November.** **Worth one line and one caution: `CLAUDE.md`
  forbids fabricating a review, DD84 has three paying customers and no
  testimonial library, and four people have paid or asked to pay in ten days.**
  **The prompt is an opportunity and also the exact place where invention would
  be disqualifying. T-331.**
- **A consumer credit-score notice** from the bank. **Personal; the score is
  withheld** and it is not the business credit file T-316 records.
- **Two more card-state notices**, off and on — **T-104 and T-327 continuing.**
- **Marketing and personal, not described further:** sourcing-marketplace
  promotions, vehicle-listing marketing, a professional-network suggestion, a
  banking-app referral offer, and **a children's device install notice. Names
  withheld** (§5).

---

## 7. The six queries

| #   | Query                                         | Result                                                    |
| --- | --------------------------------------------- | --------------------------------------------------------- |
| 1   | `category:primary newer_than:1d`              | **ZERO — seventh consecutive run.** T-308 explains it     |
| 2   | `is:important newer_than:1d`                  | **3** — and **two of the three are §1 and §2**            |
| 3   | `in:sent newer_than:1d`                       | **ZERO.** Day five (§4)                                   |
| 4   | The two triage labels, **exact**              | **Respond 35, Pitch 90 — unchanged for a third day** (§5) |
| 5   | `list_drafts newer_than:2d`                   | **ZERO new.** Total exact at **54**                       |
| 6   | `newer_than:1d -in:sent -category:promotions` | **24 estimated, 24 returned — a NON-full page**           |

**Query 6 covered the window for a second consecutive run** — 24 of 24 on a page
of 50, and **a non-full page is evidence of absence** (T-254). **Query 2 earned
its place today: two of its three hits are the day's two most consequential
findings**, and **neither would have been reached by query 1.**

---

## 8. New tasks and closures

| Task      | Title                                                                    | Priority | Due        |
| --------- | ------------------------------------------------------------------------ | -------- | ---------- |
| **T-329** | `dd84-ai-tuning` database scheduled to pause; one-year revival window    | **High** | 2026-12-11 |
| **T-330** | The front-door vendor's GitHub App wants more access; ignoring is safe   | **High** | 2026-12-11 |
| **T-331** | Google prompts for reviews on a profile; no testimonial library exists   | Normal   | 2026-12-14 |
| **T-332** | The leak gate lived only in the scratchpad and a container reset took it | **High** | 2026-12-11 |

**T-302 closes** — the 12-07 autopay drafted and is confirmed (§3).

**A-38 raised** — where should the leak gate live, when committing it here would
publish what DD84 treats as sensitive?

---

## 9. Needing the owner today

1. **Answer the Mustang lead** (T-303, T-318). **Day six.** The reply is
   written; it needs approval to send and a price — **A-21 row 1.**
2. **A-37 / T-309** — the front door, **nineteen days**, **overdue since
   yesterday** — and now **the same vendor's app is asking for more access**
   (T-330).
3. **2026-12-11** — the Capital on Tap draft, **two days out** (T-325).
4. **T-329** — the AI-tuning database. **Nothing is lost today**; the decision
   is whether that product is alive, because a pause left a year is permanent.
5. **A-38** — where the leak gate lives. **It was absent this morning and
   rebuilt; the next reset does the same thing again.**
6. **T-278** — the Colbert letter. Its deadline passed five days ago.

**No draft was prepared this run.** The one that matters has existed since
2026-12-04 and **has now waited five days for approval to send.**

---

## 10. Not checked this run

- **Stripe, PayPal, the bank, the card issuer, the prepaid provider, Square,
  Melio, Capital on Tap** — no connector or expired authorisation. **Every money
  fact here was read from a mail body.**
- **Shopify and the calendar** — **not read this run.** This is an intake.
- **Supabase** — **no tool called, deliberately.** §1's facts come from the mail
  body alone; **the project's real state was not queried.**
- **Which permissions the GitHub App is requesting** — **not established.** It
  is behind a link and **no link was followed.**
- **Whether the paused-project warning and the third repository are one
  product** — **not established.** The names match; that is all.
- **The two Business Profile dashboards** — not opened (T-313, T-331).
- **The consumer credit score** — read and **withheld**; not analysed.
- **`downdirty84-ai-tuning`** — **deliberately not opened.** Out of this
  session's GitHub scope (T-298), **even though §1 and §2 both touch it.**
- **Attachments and links** — none opened or followed.
