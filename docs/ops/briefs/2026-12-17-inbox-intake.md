# DD84 inbox and lead intake — 2026-12-17

Routine fired 10:20:47Z. Run started 10:21:15Z, both read from the clock
(T-116). **Window: since 2026-12-16T10:21Z, the close of OL-0159 — 24 hours.**

Checkout verified before any write: `HEAD` =
`origin/claude/claude-md-docs-cqvhy6` = `5605f7a`, clean, no `src/`. **147
tracked files against the prompt's 28** — ninety-fifth consecutive run. **The
container changed again overnight; all three controls and their 186 literals
survived and were confirmed before any read.**

Class A. Nothing was sent, labelled, filed, trashed or downloaded. No link was
opened.

---

## 1. A customer-facing AI agent publishes itself in five days, by default

**At 2026-12-16T16:07:37Z OpenAI confirmed that a business agent for DD84 will
publish automatically.** The message states it exactly:

> _"Your agent will be automatically published in 5 days, on December 21, 2026
> at 16:07 UTC."_ _"It'll respond to customers using your latest business info
> and agent instructions."_ _"If you connect a product catalog before launch, we
> may add it to your agent automatically."_ _"Saving changes to what your agent
> says cancels automatic publishing."_

**Two further messages the same afternoon** confirm the profile was **approved**
(16:07:07Z) and invite setup of business insights, ads and the agent
(16:01:00Z). **All three were read** — none carries an unread flag, which almost
nothing in this inbox lacks.

### Why this is different from everything else on the board

**Yesterday's GitHub App item was safe to ignore — GitHub's own text said
ignoring retains current permissions. This is the exact inverse: ignoring
publishes.**

**The approval protocol in this record assumes inaction is the safe state.**
Classes C–G gate _doing_ something — sending, publishing, changing live pricing.
**Here the boundary is crossed by doing nothing**, at a stated time, on a stated
date. **That is a shape this record has not met before**, and it is the reason
this is Critical rather than High. T-372, **A-40**.

### What the agent would be answering from

**"Your latest business info" is the problem, and the evidence is in DD84's own
registry.** `ventures.md` records its own price ladder as having been wrong in
three distinct ways when checked against the live store:

| The registry said                                     | The store said                                                      |
| ----------------------------------------------------- | ------------------------------------------------------------------- |
| Holley EFI Tuning & Diagnostics, $350/$450/$650       | **That product is ARCHIVED**                                        |
| GM/Ford/Mopar/Toyota custom ECU tuning, **$400–$650** | GM, Ford and Mopar start at **$350**; Toyota/Lexus reaches **$749** |
| 50 active products, $19.99–**$650**                   | The ceiling is **$749**                                             |

and **"six active service rungs were missing from this ladder"** — the
registry's own words — **"and they are the ones a half-diagnosed job needs."**

**So an agent answering price questions from the registry would quote prices the
registry has already been corrected for.** T-373.

### And it would do the one thing A-21 exists to prevent

**A-21 is "Set the price on two delivered jobs, and authorise quoting it" —
approved, with row 1 held.** The held row is **the authorisation to quote.**

**An automated agent answering customers about price does exactly what that hold
forbids a human from doing**, and does it without a gate, at scale, from content
the registry has corrected. **That is not a side effect of publication; it is
publication's main function.**

**The catalogue clause compounds it.** OpenAI offers to add a connected product
catalogue automatically. The storefront holds **103 products with one order in
its lifetime** (T-344), at prices whose odd cents read as automatic supplier
markup rather than chosen price points (12-11 cash review). **An agent quoting
those is quoting a dropship markup as DD84's price.**

### A seven-day collision nobody has set up on purpose

| Date           | Event                                              |
| -------------- | -------------------------------------------------- |
| **2026-12-21** | The agent publishes and starts directing customers |
| **2026-12-28** | **The front door switches off** (A-37, T-309)      |

**For seven days an AI agent would send customers to a website that then goes
dark**, and A-37 — the packet that decides the front door — is still pending.
T-374.

### What is not asserted

**Nothing here says the agent would behave badly.** It says the content it draws
on has a documented correction history, the pricing gate that governs this
record would not apply to it, and the destination it points at has a scheduled
end date. **Whether any of that produces a wrong answer to a real customer is
not established and cannot be from here** — **which is itself the reason to look
before 16:07Z on the 21st rather than after.**

**The escape hatch is stated in the message and costs nothing:** saving any
change in the agent builder cancels automatic publishing, and the builder also
allows keeping it unpublished outright. **Both are owner actions on a live
system and neither is this run's to take.**

---

## 2. The rest of the window

| Finding                                                                                               | Why it matters                                                                                                                                                        | Task         |
| ----------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| **A third CI failure** on the AI tuning repository — "All jobs have failed" on a studio preview build | Development continues and keeps failing, against a database paused since 12-10 (T-329, T-340). Repo outside this session's GitHub scope, so the run could not be read | **T-375**    |
| **A second vendor software release notice**                                                           | **Confirms T-371**: these are release notifications, not licence expiries. The 12-11 worry is closed for good, not just once                                          | **T-376**    |
| A debit card switched off again, 12-16T17:13:26Z                                                      | The pattern did not stop. Sixth consecutive day with at least one card-control alert                                                                                  | T-351, T-352 |
| A card issuer's advisory on **"security tips when using AI agents"**                                  | Arrived the same day the business approved an agent to speak for it. **Coincidence, noted and not drawn on**                                                          | —            |
| A fast-food order receipt carrying name, address and telephone                                        | **Personal. Counted and nothing more** — the address and telephone are withheld                                                                                       | —            |

---

## 3. Window totals

| Query                                         | Result                                    |
| --------------------------------------------- | ----------------------------------------- |
| `category:primary newer_than:1d`              | **16** on a page of 25 — complete (T-254) |
| `in:sent newer_than:1d`                       | **zero**                                  |
| `newer_than:1d -in:sent -category:promotions` | **30** on a page of 50 — complete         |
| `list_drafts newer_than:2d`                   | **zero**                                  |

Exact label counts (T-319 — `threadsTotal`, never an estimate):

| Label                       | Threads | Unread | Change since 12-16 |
| --------------------------- | ------- | ------ | ------------------ |
| SENT                        | **291** | 8      | **unchanged**      |
| Respond                     | 35      | 28     | **unchanged**      |
| Pitch                       | 90      | 77     | **unchanged**      |
| DRAFT                       | **54**  | —      | **unchanged**      |
| INBOX                       | 25,636  | 23,169 | **+61 / +53**      |
| SPAM                        | 187     | 184    | +4                 |
| DD84 Dyno Facility Outreach | 13      | 0      | unchanged          |

**Nothing was sent, corroborated independently**: `SENT` stands at 291 threads
and 533 messages, identical for a fourth consecutive reading. **Saturday 12-13's
tune delivery remains the only message out of this account in twelve days.**

**Respond has held at 35 threads and 28 unread for fifteen consecutive days**,
and DRAFT at 54. **Nothing is newly awaiting a send decision.**

**New customer enquiries: zero.** Fourteenth consecutive run with none — **and
the business approved an automated system to answer customer questions on the
same day that count reached fourteen.**

---

## 4. Not read this run

**Fourteen of the 30 swept threads were not opened** — promotional,
developer-tool and newsletter traffic by sender. **The two companion OpenAI
messages were read only to the extent of their subjects and snippets**; the one
quoted above was read in full, which is where every quotation in §1 comes from.

**Not available:** Stripe (no MCP server), PayPal (sign-in refused 12-11), bank
and card connectors (none exist), and the AI tuning repository (outside this
session's GitHub scope).

---

## Count

**New leads: 0. New tasks: 5** — T-372 to T-376, one closed on arrival. **One
new packet: A-40.** **Drafts awaiting approval to send: 54, none new.**

**Needing the owner before 2026-12-21T16:07Z — four days and six hours from this
run:**

1. **Decide the ChatGPT agent (A-40, T-372).** Publish it, edit it, or keep it
   unpublished. **Doing nothing publishes it.** The escape hatch is free and is
   named in §1.
2. **If it publishes, the price ladder is the thing to fix first (T-373)** — the
   registry records its own ladder as wrong in three ways and missing six rungs.
3. **A-37 decides whether the front door survives 2026-12-28 (T-374)** — seven
   days after the agent would start pointing customers at it.

Still open and unchanged: **Saturday's delivery at day 4** (T-350), **the dealer
packet at day 74** (T-367), **the $10,703 quote one day past due** (T-362), and
**"ignore" still unsaid to the GitHub App** (T-368), which was priority one on
each of the last two briefs.
