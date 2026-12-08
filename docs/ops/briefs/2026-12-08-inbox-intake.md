# DD84 inbox and lead intake — 2026-12-08

Run 10:20:57Z–10:25:03Z. **Both read from the clock** (T-116). Routine fired
10:20:42Z against a weekday 10:20Z schedule.

**Window: since 2026-12-07T10:21Z** (OL-0142) — **twenty-four hours.**

**Class A** — read, triaged and drafted. **Nothing was sent, forwarded or
replied to. No label was applied, no thread moved, no mail state changed. No
link was followed and no attachment downloaded.**

Checkout verified: `HEAD` = `origin/claude/claude-md-docs-cqvhy6` =
**`4040d31`**, clean, no `src/`, **131 tracked files against the prompt's 28 —
eightieth run reporting the drift** (A-10).

**Six queries run, all six reported. 31 threads reviewed from metadata, 4 read
in full. 5 actionable, no new lead, no draft prepared.**

---

## 1. A fourth person-to-person transfer arrived, and it is not revenue

**Thread `1a252318bf08e2db`, 2026-12-07T20:28Z, unread.** A transfer arrived
through the bank's person-to-person service.

**Its memo reads "Gas".**

**That one word is the whole finding.** The $600 of 11-30 and the $550 and $350
of 12-02 were **published in full** because their memos read **"tune for
yukon"** and **"Tune"** — they were identifiably customer revenue, which **A-13
permits.** **This one says fuel.**

|           | 11-30 and 12-02              | 2026-12-07                            |
| --------- | ---------------------------- | ------------------------------------- |
| Memo      | **"tune for yukon", "Tune"** | **"Gas"**                             |
| Character | **Customer revenue**         | **Not revenue**                       |
| Amount    | **Published** under A-13     | **Withheld** — personal, non-business |

**So the amount is withheld and the payer is withheld.** **A-32 — "may personal,
non-business outflows be recorded here?" — is pending and this is the inflow
side of the same question.** Name withheld under §5 and A-17 regardless of A-32.

**It must not be counted as revenue, and the reason it must not is the same rule
that let the other three be published.** **The memo field has been carrying the
whole distinction for three weeks, and this is the first time it pointed the
other way. T-324.**

---

## 2. A fourth dated outflow — 2026-12-11

**Thread `1a2548ffb765f95a`, 2026-12-08T07:30Z, unread.** Capital on Tap, a
business card issuer, confirms **a payment scheduled to draft automatically on
2026-12-11.**

**The amount is withheld under A-30** — the pending packet that asks whether
vendor and lender outflow amounts may be published here — **with A-19 as the
account-level backstop.** **The bank-statement descriptor and the account digits
are withheld under §5.**

**The date is not withheld, because a date is not a figure: 2026-12-11, three
days out.**

**What can be said about the shape, and it matters:** **the account this will
draft from is the same account the 2026-12-06 cheque credited into** (T-315).
**One instrument, one deposit in, one scheduled draft out, three days apart.**

**This is the fourth dated outflow this record is carrying:** the
print-on-demand renewal that went through on 12-04, the card autopay dated
12-07, this draft on 12-11, and the front-door subscription's cancellation on
12-28. **T-325.**

**And one thing is not established:** **no confirmation of the 12-07 autopay
appears anywhere in this window.** T-302 said it was scheduled; **whether it
drafted is unknown, not assumed.**

---

## 3. An owner action, and it lands on an open scope question

**Thread `1a25118a50c7fca4`, 2026-12-07T15:21Z: "Welcome to Digital Ready … You
just joined".** **The owner enrolled DD84 in a national small-business
programme.**

**Yesterday's opportunity scan reached that same programme and set it aside** —
**"national, not Georgia", and the date it found was a decision date rather than
an application deadline** (OL-0144, §3.3). **The scan ran 11:25–11:32Z. The
enrolment is timestamped 15:21Z, about four hours later.**

**The sequence is stated and the causation is not claimed.** This repository is
not something the owner is known to have read in those four hours, and **nothing
here establishes that the scan prompted anything.**

**What is substantive:** **enrolment is the step that makes a business eligible
to apply**, so the programme the scan dismissed on scope is now one DD84 is
inside. **That is T-323's question arriving from the other direction** — the
scan's Georgia scope excluded it, and the owner joined it anyway. **T-326.**

---

## 4. The card was off long enough to be chased

**Three more card-state notices in twenty-four hours**, and **one of them is a
kind this record has not seen before:**

| Notice                                              | New?    |
| --------------------------------------------------- | ------- |
| "Your debit card is turned off"                     | No      |
| **"Reminder: Your debit card is still turned off"** | **Yes** |
| "Your debit card is turned on"                      | No      |

**A reminder is sent because a state persisted.** Every prior notice in T-104's
series recorded a toggle; **this one records a duration.** **The card was off
long enough for the bank to chase it**, which is a different fact from the
toggling and sits oddly beside **yesterday's declined card-link verification**
(T-317), **which failed for exactly that reason.**

**No mechanism is asserted** — T-104 already records the toggling as
programmatic and nothing here explains it. **T-327.**

---

## 5. Nothing sent, now on day four — and two instruments agree

**Query 3, `in:sent newer_than:1d`: zero.** **That is four consecutive days with
nothing sent from this account** (12-04 to 12-08).

**And the label resource corroborates it independently.** `SENT` reads **290
threads and 532 messages — identical to yesterday's reading.** **Two
instruments, one conclusion, and neither is an estimate.**

**Consequences, all already on the board:**

- **The Mustang lead is unanswered on day five.** It arrived 2026-12-03T15:12Z,
  the reply has been drafted since 12-04, and **it needs approval to send and a
  price** (T-303, T-318 — **T-318 comes due today**).
- **The Ram follow-up is unsent on day eight** (T-277).
- **The Colbert letter is unsent on day eight**, and **the reply it asked a city
  hall for was due 12-04 — four days ago** (T-278).

---

## 6. The exact instrument, one day on

**T-319 adopted `list_labels` yesterday because it returns counts rather than
estimates. Twenty-four hours later it pays for itself.**

| Measure                   | 2026-12-07 | 2026-12-08    | Change        |
| ------------------------- | ---------- | ------------- | ------------- |
| Inbox threads             | 25,138     | **25,195**    | **+57**       |
| Inbox unread              | 22,689     | **22,744**    | **+55**       |
| `[Superhuman]/AI/Respond` | 35 (28 u)  | **35 (28 u)** | **unchanged** |
| `[Superhuman]/AI/Pitch`   | 90 (77 u)  | **90 (77 u)** | **unchanged** |
| Drafts                    | 54         | **54**        | **unchanged** |
| Sent threads              | 290        | **290**       | **unchanged** |

**Fifty-seven threads arrived in a day and fifty-five of them are unread.
Nothing was triaged, nothing was drafted, nothing was sent.** **An estimate
could not have produced a single line of that table** — yesterday the same query
returned 108 where the labels said 35 and 90. **T-328.**

---

## 7. Other mail in the window

- **The dropship storefront is live in a shopping channel.** Google's merchant
  tooling is prompting **"Merry Market by DD84"** to set a free-shipping
  threshold (`1a2540f89e0076ed`). **T-299 recorded the store; this says it is
  configured enough to be nudged.** Not opened.
- **A card issuer's offer whose subject oversells it.** The subject reads "an
  offer for an additional line of credit"; **the content is eligibility for a
  consumer card** (`1a252c8aed8d763f`, in promotions). **The third
  lender-or-card solicitation in the pattern T-295 records.** No action.
- **A semiconductor vendor's software notification** — calibration tooling
  adjacent, **not read.**
- **A cold pitch from a personal address** offering storefront-flow consulting —
  **address withheld**, no action.
- **Personal mail, not business, and not described further:** a food-order
  receipt, a gift-card notice, and **family device notifications naming
  children's devices.** **Names withheld under §5.**

---

## 8. The six queries

| #   | Query                                         | Result                                                                                         |
| --- | --------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| 1   | `category:primary newer_than:1d`              | **ZERO — sixth consecutive run.** T-308 explains it: DD84's form mails from a no-reply address |
| 2   | `is:important newer_than:1d`                  | **3** — one of them is §7's oversold credit offer; the other two are marketing                 |
| 3   | `in:sent newer_than:1d`                       | **ZERO.** Day four (§5)                                                                        |
| 4   | The two triage labels, **exact**              | **Respond 35, Pitch 90 — both unchanged** (§6)                                                 |
| 5   | `list_drafts newer_than:2d`                   | **ZERO new.** Total exact at **54**                                                            |
| 6   | `newer_than:1d -in:sent -category:promotions` | **31 estimated, 31 returned — a NON-full page**                                                |

**Query 6 covered the window this run rather than filling a page.** **31 of 31
returned on a page of 50**, and **a non-full page is evidence of absence**
(T-254). **This is the first run in several where the sweep can be said to have
covered the window** — the last four all returned full pages of 50 and said so
(T-44).

---

## 9. New tasks

| Task      | Title                                                               | Priority   | Due        |
| --------- | ------------------------------------------------------------------- | ---------- | ---------- |
| **T-324** | A 4th person-to-person transfer, memo "Gas" — not revenue           | **High**   | 2026-12-10 |
| **T-325** | Capital on Tap auto-draft 2026-12-11; 4th dated outflow             | **High**   | 2026-12-10 |
| **T-326** | Owner enrolled in a national programme the scan set aside on scope  | **Normal** | 2026-12-11 |
| **T-327** | A card-off _reminder_ — the first notice recording a duration       | **Normal** | 2026-12-11 |
| **T-328** | +57 inbox threads in a day, +55 unread; triage and drafts unchanged | **Normal** | 2026-12-11 |

**No packet raised.** A-32 already asks the question §1 runs into, A-30 already
asks the one §2 runs into, and **neither needs a second packet to say so.**

---

## 10. Needing the owner today

1. **Answer the Mustang lead** (T-303, **T-318 due today**). **Day five.** The
   reply is written; it needs approval to send and a price — **A-21 row 1.**
2. **2026-12-11** — the Capital on Tap draft, **three days out**, from the
   account the 12-06 cheque credited into (T-325, T-315).
3. **T-315** — **what was the cheque?** Still unanswered, and **due today.**
4. **A-37 / T-309** — the front door, **twenty days**, **due today.**
5. **T-324** — **confirm the "Gas" transfer is personal**, so it stays out of
   every revenue figure.
6. **T-278** — the Colbert letter. Its deadline passed four days ago.

**No draft was prepared this run.** The one that matters has existed since
2026-12-04 and **has now waited four days for approval to send.** **A second
draft would not make the first one leave.**

---

## 11. Not checked this run

- **Stripe, PayPal, the bank, the card issuer, the prepaid provider, Square,
  Melio** — no connector or expired authorisation. **Every money fact here was
  read from a mail body.**
- **Shopify and the calendar** — **not read this run.** This is an intake; the
  daily brief reads them.
- **Whether the 12-07 card autopay actually drafted** — **not established.** No
  confirmation appears in the window.
- **What the "Gas" transfer was for beyond its memo** — not established, and not
  guessed.
- **The merchant-tooling prompt** and **the dropship storefront** — not opened
  (T-299).
- **The semiconductor vendor's notification** — not read.
- **The national programme's grant terms** — **not read.** The scan recorded a
  2027-01-12 decision date and **no application deadline was established**
  (OL-0144).
- **`downdirty84-ai-tuning`** — **deliberately not opened.** Out of this
  session's GitHub scope (T-298).
- **Supabase** — no tool called.
- **Attachments and links** — none opened or followed.
