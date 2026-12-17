# DD84 daily command brief — 2026-12-17

Routine fired 10:50:32Z. Run started 10:50:55Z and finished 10:56:27Z, **both
read from the clock, not estimated** (T-116).

Checkout verified: `HEAD` = `origin/claude/claude-md-docs-cqvhy6` = `399db7a`,
clean, no `src/`. **148 tracked files against the prompt's 28** — ninety-sixth
consecutive run.

**Today's intake ran at 10:21Z (OL-0161) and is cited rather than repeated.**
The calendar and the full Shopify catalogue were read fresh at 10:51Z.

Class A. Nothing was sent, published, charged or changed. Nothing written into
`docs/growth/`.

---

## 1. The catalogue an AI agent may publish from, read in full for the first time

This morning's intake found that **a customer-facing agent publishes itself at
2026-12-21T16:07Z**, that it answers from "your latest business info", and that
**a connected product catalogue may be added to it automatically** (A-40, T-372,
T-373).

**So this run read the catalogue — all of it.** 103 products across two pages,
`hasNextPage` false on the second, so **the set is complete.**

| Measure           | Live, read 10:51Z |
| ----------------- | ----------------- |
| Products          | **103**           |
| **ACTIVE**        | **94**            |
| **DRAFT**         | **6**             |
| **ARCHIVED**      | **3**             |
| **Price floor**   | **$4.65**         |
| **Price ceiling** | **$777.63**       |

### The registry was corrected seven weeks ago and is wrong again

`ventures.md` carries a correction dated **2026-10-29**, made against the live
store. **That correction is now stale in all three of its terms:**

|                 | Registry said | Registry's own 10-29 correction | **Live today** |
| --------------- | ------------- | ------------------------------- | -------------- |
| Active products | 50            | —                               | **94**         |
| Ceiling         | $650          | **"The ceiling is $749"**       | **$777.63**    |
| Floor           | $19.99        | —                               | **$4.65**      |

**This is the finding, and it is sharper than "the ladder is stale".** The
ladder **was** corrected, deliberately, against the live store, and **it went
stale again in seven weeks.** **An agent answering price questions from it would
be wrong about the range in both directions** — understating the ceiling by
$28.63 and overstating the floor by more than fourfold.

**That is not an argument against the agent. It is the measurement A-40
needed**, and it is now on the record rather than asserted. T-378.

### Draft and archived products exist, and nobody has established what a feed does with them

**Six products are DRAFT and three are ARCHIVED** — nine that are not meant to
be customer-visible, with `publishedAt` null on every one of them.

**Whether an automatically-connected catalogue feed excludes them is not
established**, and this run cannot establish it: the agent builder is a live
system and Class A does not reach it. **It is raised as a question, not a
claim.** T-380.

### One price stands out

**One product is priced at exactly $500.00**, published 2026-09-15, in a
catalogue where almost every other figure carries odd cents — $413.94, $310.33,
$777.63 — the signature of an automatic markup on a supplier cost. **A round
number among those reads as a price somebody chose.** Noted, not interpreted.

---

## 2. A correction to this record's own figure

**The 2026-12-11 cash review reported an acrylic ornament at "$19.96–$157.44".
That ceiling is wrong. The product's real range is $19.96–$746.48.**

**The cause was a partial read presented as a range.** That run queried
`variants(first: 3)` and saw $19.96, $80.48 and $157.44 — **and the product has
more variants than three.** Today's read takes the price range from the product
itself rather than from a sample of its variants.

**This is T-44's lesson in a new place**: a full page is evidence of a filled
page, not of a covered set — and **three variants are not a product's price
range.** The 12-11 brief called $157.44 "an outlier worth checking"; **the
actual ceiling is nearly five times that and sits a whisker below the
catalogue's overall maximum.** T-379.

---

## 3. Appointments

**The calendar holds nothing for 17–22 December.** Read live at 10:51Z over a
window chosen to span the agent's publication date. **Twentieth consecutive
empty reading.**

**December 21 is empty.** The date the agent publishes carries no entry, no
reminder and no note — **the same finding as yesterday's Christmas Eve question,
in a second place: the calendar does not know about the things with deadlines.**

---

## 4. Money moved

**Shopify: zero.** `ordersCount` remains **EXACT = 1** for the store's lifetime.
**Six consecutive readings identical.**

**Nothing was sent in 24 hours** (OL-0161). **12-13's tune delivery remains the
only message out of this account in twelve days**, still unpriced and
uninvoiced.

**Not available:** Stripe (no MCP server), PayPal (sign-in refused 12-11),
Shopify Balance (token lacks `read_shopify_payments`), bank and card issuer (no
connector). **No total here spans a system that could not be read.**

---

## 5. Overdue work

**310 of 334 open rows are past due — 92.81%.** **Sixty-six rows are Critical
and open.**

**The share fell for the first time in six runs, and nothing was closed to cause
it.** The past-due count is unchanged at 310; the three rows this run added are
not yet due, so the denominator grew and the percentage dropped. **That is
arithmetic, not progress** — said plainly here so the next run does not read the
dip as recovery.

| Task | Age       | Status          | Gate              | What it is                        |
| ---- | --------- | --------------- | ----------------- | --------------------------------- |
| T-11 | **+119d** | Blocked         | **A-05 approved** | Stripe products and prices        |
| T-13 | **+112d** | Blocked         | **A-06 approved** | Legal review of the ten documents |
| T-52 | +66d      | Awaiting Owner  | A to report       | An unread credential phish        |
| T-64 | +64d      | In Verification | A-21 approved     | A second tuning job, priced $350  |

**T-11 and T-13 are owner actions, approved in August, and are not reported as
agent work.**

**Three rows fell due today** — T-376 (closed on arrival), and two carried from
the intake. **Nothing new fell due that was not created this morning.**

---

## 6. Customer risk

| Risk                                           | State                                    | Task            |
| ---------------------------------------------- | ---------------------------------------- | --------------- |
| **The agent publishes itself**                 | **4 days 5 hours from this run**         | **T-372, A-40** |
| Saturday's delivery — no job, price or invoice | **Day 4**                                | T-350           |
| The dealer packet, unread                      | **Day 74**; chase unanswered **57 days** | T-367           |
| The Mustang (T-303)                            | **Day 14**, price-gated on A-21          | T-303           |
| The referral-partner approach                  | **Unanswered 6 days**                    | T-355           |
| $1,049 of priced work                          | **Still no invoice**                     | T-185, T-221    |

**Respond has held at 35 threads and 28 unread for fifteen consecutive days.**

---

## 7. Approvals pending

**Twenty-two packets.** **A-21 gates seventeen rows and remains the largest
blocker**, ahead of A-30 at sixteen — and §1 is the reason: **the authorisation
A-21 holds is the authorisation to quote a price, and the channel publishing on
the 21st quotes prices automatically.**

A-19 fourteen, A-25 twelve, A-32 nine, A-31 and A-37 five each.

**A-37 matters on the same clock.** It decides the front door, which switches
off **2026-12-28** — seven days after the agent starts pointing customers at it.

---

## 8. Top three execution priorities

**1. Decide A-40 before 2026-12-21T16:07Z — four days and five hours from this
run.** Publish deliberately, edit to cancel automatic publication, or hold it
unpublished. **Doing nothing publishes it.** _Owner action._

**2. If it publishes, fix the price range first (T-378).** §1 measured it: the
live catalogue is **$4.65–$777.63 across 94 active products**, and the
registry's own seven-week-old correction already understates the ceiling and
overstates the floor. _Owner action, and the figures are now on the record._

**3. Say "ignore" to the GitHub App (T-368).** Third brief running. **One word,
no cost, no risk, closes a past-due compliance row.** _Owner action._

---

## Is it a quiet day?

**The reads were quiet; this brief was not.** Shopify is unchanged for a sixth
reading, the calendar is empty for a twentieth, and nothing was sent.

**But the run produced two things that were not in the record this morning:** a
complete measurement of the catalogue an agent may publish from, and **a
correction to this record's own figure that nobody had caught.** **Neither
required a decision from anybody to obtain, which is why this run obtained
them** — and both feed a decision that expires on Monday.

**All three priorities remain the owner's.** The first has a deadline that
arrives whether or not anyone acts.
