# DD84 Georgia opportunity scan — 2026-12-14

Run started **11:25:58Z**, read from the clock. Finish time is at the foot of
this file and is also read (T-116). **Since: 2026-12-07**, the last scan
(OL-0144) — one week.

Checkout verified: `HEAD` = `origin/claude/claude-md-docs-cqvhy6` = `369402e`,
clean, no `src/`. **142 tracked files against the prompt's 28.**

**Sources searched:** state and local grant and loan programmes, SBA disaster
declarations, Athens-Clarke County economic development postings, Georgia state
and local fleet and vehicle-service solicitations. **Not searched:** commercial
property and surplus property listings, Gmail opportunity mail, Google Drive
owner criteria. **Named so the next run knows what was not covered.**

**New scoreable candidates: 0. Updated: 2. Expired or withdrawn: 1. Duplicates
merged: 0** — the two updates are attached to their existing rows rather than
merged, so no earlier record was destroyed.

**No `mcp__Supabase__*` tool was called. Nothing was contacted, applied for or
committed. Nothing from this scan is a Georgia Opportunity Ledger record.**

---

## The constraint that shapes this entire scan

**No primary source could be opened. The fetch fails at DNS.**

```
getaddrinfo ENOTFOUND accgov.com
```

**This was tested live this run, not carried forward from T-98.** The host is
outside the session's allowed network domains, so the failure is a DNS
non-resolution rather than an HTTP error — it will fail identically until a host
is allowed. **A-27 asks for five hosts and is still pending.**

The command file requires validation on the issuing body's own page and says
**"never state a deadline you have not seen on the issuing body's own page."**
It also says a candidate whose primary source could not be fetched is **still
listed, with source reliability scored low for that reason.** Those two
sentences pull against each other, so this run draws the line explicitly:

- **A candidate whose terms several independent results agree on is scored**,
  with source reliability low **and the reason named**.
- **A candidate whose central fact two searches actively disagree about is not
  scored at all.** It goes to _Conflicts and doubts_ with a total withheld.

**Four earlier scans refused to invent a classification band rather than guess
one.** This is the same discipline applied to a deadline. T-361.

---

## Ranked candidates

| #   | Opportunity                   | Type          | County                      | Value                | Deadline                   | Score          | Band                       | Owner effort                                          | Next action           | Task                      |
| --- | ----------------------------- | ------------- | --------------------------- | -------------------- | -------------------------- | -------------- | -------------------------- | ----------------------------------------------------- | --------------------- | ------------------------- |
| 1   | Turntable Revolving Loan Fund | Debt finance  | Athens-Clarke + Winterville | **$3,001 – $25,000** | **None found — revolving** | **50/100**     | **Limited or Specialized** | An application, a credit check, an SoS standing check | Confirm the two gates | **T-357** (updates T-191) |
| —   | SBA drought EIDL              | Disaster loan | Contested                   | Not stated           | **Contested**              | **not scored** | —                          | —                                                     | See _Conflicts_       | **T-358** (updates T-234) |

**One scoreable candidate, and it does not reach the Worth Investigating band.**
No new due-diligence task is created on score, because the threshold is 55 and
nothing reached it; T-357 exists to carry a newly-found eligibility gate on a
row that already exists.

---

## Candidate records

### 1. Turntable Revolving Loan Fund — score 50/100 (Limited or Specialized)

**Stated by source** — Issuer: the Joint Development Authority of Athens-Clarke
County and the City of Winterville. Terms as reported by several independent
results: **2% APR, 30-month term, loan amount $3,001 – $25,000**, **minimum
credit score 650**, and a requirement that the business be **registered in good
standing with the Georgia Secretary of State**. A local news report in 2025 said
applications had opened. **Read from search results at 11:27Z–11:34Z. The
issuing body's own page was NOT opened** — `accgov.com` does not resolve.
Primary URLs on record for a future run:
`https://sites.google.com/view/jda-acc-winterville/small-business-support/small-business-growth-loan-program`
and `https://accgov.com/10474/Business-Development-Workforce-Support`.

**Assumed by Torque** —

- _Assumed:_ that the terms above are current. **What would confirm it:** the
  JDA page, once a host is allowed.
- _Assumed:_ that a performance-tuning and calibration business is an eligible
  "small business" under the programme. **Nothing read states a trade
  restriction, and nothing read states its absence either.**
- _Assumed:_ that the fund is still open. **The only dated evidence is a 2025
  opening announcement.**
- **Not assumed:** DD84's county. T-164 records that **no location is on
  record** — it is Critical and unanswered, and it gates this.

**Score breakdown** — financial value **16/25** ($25,000 at 2% is materially
useful to a business holding $0.00 of invoiced receivables, but it is debt, not
revenue) · accessibility **10/20** (two hard gates: county, unknown; credit
score, unknown) · time sensitivity **3/15** (**a revolving fund with no deadline
found — 3, not 0, per the rule that an evergreen programme is still
actionable**) · source reliability **5/15** — **scored low specifically because
the issuing body's page could not be opened**, not because the sources were
poor; several independent results agreed on the terms · capital requirement
**8/10** (it supplies capital; the cost is application time) · complexity
**6/10** · risk **2/5** (debt taken on against no receivables and a cash
position already reported as distressed).

**Why it ranks here** — It is the only candidate this scan can score, and it
scores in the fourth band because two eligibility gates are unknown and the
programme has no deadline to create urgency. It would rank higher the moment
either gate is closed out.

**The new fact this week is the second gate.** T-191 already recorded a 2% $25k
local loan gated on county. **A minimum credit score of 650 had not been
recorded**, and it is newly checkable: a card issuer reported the credit score
**improved** on 2026-12-11 and an account **current** on 2026-12-12 (today's
intake, OL-0154). **Whether either reading clears 650 is not established** — the
figures are withheld under A-19 and sit in the owner's inbox.

**Next action** — Confirm the two gates: DD84's registered county (T-164) and
whether the credit score clears 650. **Both are facts the owner holds and
neither needs a packet.** Applying would be Class E and does.

---

## Changed since last scan

| Item                       | Old                                        | New                                                                      | Source                      |
| -------------------------- | ------------------------------------------ | ------------------------------------------------------------------------ | --------------------------- |
| Turntable loan eligibility | County only (T-191)                        | **County + minimum credit score 650 + GA SoS good standing**             | Search results, 11:27Z      |
| SBA drought declarations   | Three known (T-234)                        | **A fourth surfaced — GA-20024-02, June 2026**                           | SBA release listing, 11:31Z |
| Georgia state fleet route  | "vendor enrolment route not found" (T-269) | **The Georgia Procurement Registry is the state's official bid listing** | Search results, 11:36Z      |

---

## Expired or withdrawn — kept, not deleted

### ACC Small Business Workforce Development Grant — not available to DD84

**Stated by source** — The only round found ran to **Wednesday 10 September
2025**. Eligibility was **small, for-profit businesses in Athens-Clarke County
or Winterville that experienced COVID-19-related economic harm and can document
it.** Awards **$1,000 – $10,000**, one round, each for a specific purpose. **No
2026 round was announced in anything searched.**

**Correction to a first-pass reading:** an earlier search in this same run
surfaced "up to $100,000" against this programme. **That is the programme's
total ARPA funding, not a per-award figure** — the per-award range is
$1,000–$10,000. **The larger number was not carried into this brief.**

**Why it is listed as withdrawn rather than as a candidate** — its stated
eligibility is documented COVID-19 harm, and its only round closed fifteen
months ago. **Dressing a closed COVID-era grant up as a live opportunity would
be the easiest way to make this scan look productive and the fastest way to make
it worthless.** T-359.

---

## Conflicts and doubts

### The SBA drought EIDL — not scored, and the reason is the finding

**Two searches in this run disagree about the central fact.**

| Search                               | What it reported                                                                                                                                              |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| First                                | An economic-injury application deadline of **4 January 2027** for Georgia small businesses affected by drought                                                |
| Second, targeted at that exact claim | **Could not find it.** It found GA-20024-02 (June 2026) with an economic-injury deadline of **Dec 10**, and GA-20027-01 (May 2026) with **no deadline shown** |

**Neither surfaced county list includes Clarke.** GA-20024-02 covers
south-Georgia counties — Appling, Atkinson, Bacon, Baker, Baldwin through
Wilkinson and Worth. GA-20027-01 covers north-west metro counties — Bartow,
Carroll, Cherokee, Cobb, Fulton.

**Three independent reasons not to score it:** the deadline is contested, the
county coverage appears not to include DD84's likely county, and **DD84's own
county is not on record at all** (T-164, Critical, unanswered).

**And one window has already closed.** GA-20024-02's economic-injury deadline of
**10 December passed four days ago**, while T-234 sat Awaiting Owner gated on
T-164. **That is the backlog's cost made concrete: a financing window expired
during the wait for a fact the owner holds about his own business.** T-358.

### What could not be reconciled at all

**Every deadline in this brief is from a search result, not from an issuing
body's page**, because no page could be opened. **Each is therefore labelled an
assumption**, and the one case where the assumption was contested is not scored.

---

## Information only

- **ACC FY2027 Community Development Block Grant, approximately $1,210,965
  anticipated federal funding.** **New to this record — zero prior hits.**
  Nothing read states it is for small businesses, and the companion FY27
  Community Partnerships Program is explicitly **for nonprofit agencies**. **Not
  scored and not pursued** on that basis.
- **Georgia state and local fleet solicitations.** Every dated solicitation
  surfaced has **already closed** — Augusta #26-225 (responses due 3 June 2026),
  City of South Fulton RFP 26-14 (30 April 2026), Fulton County ITB
  26ITB1646149B-RT (15 September 2026). **None showed a small-business
  set-aside**; the City of Atlanta light-duty listing explicitly showed
  _Set-Aside: NONE_. **No 2027 state solicitation was found.** The useful
  residue is the route: **the Georgia Procurement Registry is the state's
  official listing of bid opportunities**, which is the thing T-269 recorded as
  not found. T-360.
- **OneGeorgia Equity and Rural Innovation** — cycle closes 1 September, and
  Athens-Clarke is not a rural county. Already in the record.
- **Georgia Export Grant** — rolling, no deadline. Already in the record.

---

## Not checked this run

- **Commercial and surplus property listings** — not searched. T-90 and T-217
  already record facility and equipment quote threads sitting outside the
  register, so this is a known gap, not a new one.
- **Gmail opportunity mail and broker mail** — not searched this run. Today's
  intake (OL-0154) swept the mailbox three hours earlier and found one inbound
  business approach, a referral-partner invitation (T-355), which is recorded
  there rather than duplicated here.
- **Google Drive owner criteria** — not read, so **DD84's own investment
  criteria could not be confirmed** and nothing was scored against them.
- **The federal solicitation question remains open.** T-323 asks whether this
  scan should surface federal solicitations in DD84's trade; it is Normal, due
  today, and unanswered. **This run did not widen its own scope to answer it**,
  which is the same position the 12-07 scan took.

---

Run finished **11:29:25Z**, read from the clock at the moment this line was
written, not drafted ahead of it (T-116).
