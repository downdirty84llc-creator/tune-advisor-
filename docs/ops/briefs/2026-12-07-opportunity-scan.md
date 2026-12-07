# DD84 Georgia opportunity scan — 2026-12-07

Run started 10:04:36Z (read from the clock). Finish time: see the operating log
entry OL-0142, which records it as read when this file was written. **Since:**
the 2026-11-30 scan (OL-0131 series, brief `2026-11-30-opportunity-scan.md`).

**Class A.** Nobody was contacted, nothing was applied for, no capital was
committed. **No `mcp__Supabase__*` tool was called.** Nothing here is input for
the Georgia Opportunity Ledger, which is a different business.

**Sources searched:** web search (state small-business grants, GA@WORK supplier
registration, Georgia SSBCI, SBA Georgia drought declarations, Georgia
public-sector vehicle-repair solicitations); Gmail (opportunity terms since
2026-11-30). **Not searched:** commercial-property listings, county tax and
auction pages, development authorities, utility incentives, labour-market and
construction-price data, Grants.gov and SAM.gov directly, competitor moves,
Google Drive. See §6.

**New: 1. Updated: 2. Expired or withdrawn: 0. Duplicates merged: 0.**

---

## 0. Instruments

**This session was created with the repository attached** — on branch
`claude/kind-keller-lnym6u` at `8d8a592`, the same commit as
`origin/claude/claude-md-docs-cqvhy6`. That is the A-10 symptom absent for this
run, which is worth recording without concluding A-10 is fixed.

**Primary sources still cannot be opened.** `WebFetch` on `doas.ga.gov` failed
with `ENOTFOUND` — the host is outside the session's allowed network. **Ninth
consecutive scan to open no primary source (A-27).** Every "stated by source"
block below is **relayed by the search layer, not read**, and source reliability
is capped for that reason.

---

## 1. Ranked candidates

| #   | Opportunity                                                | Type           | County / scope              | Value                                               | Deadline                              | Score      | Band                       | Owner effort                  | Next action                                 | Task      |
| --- | ---------------------------------------------------------- | -------------- | --------------------------- | --------------------------------------------------- | ------------------------------------- | ---------- | -------------------------- | ----------------------------- | ------------------------------------------- | --------- |
| 1   | **GA@WORK Marketplace supplier registration** (carried)    | Revenue access | Statewide                   | Not quantified — access, not an award               | Rolling — none                        | **56/100** | **Worth Investigating**    | One online registration       | Confirm fee, then register (**A-34**)       | T-267     |
| 2   | **SBA drought EIDL, declaration GA-20024 / 21522** (new)   | Disaster loan  | Long GA list; Clarke shown  | Up to $2,000,000 loan, sized to proven injury       | **2026-12-10 — three days** (relayed) | **49/100** | **Limited or Specialized** | County check, then SBA filing | **Owner: check county list today**          | **T-313** |
| 3   | **Georgia SSBCI — Small Business Credit Guaranty** (T-281) | Loan guaranty  | Statewide, not county-gated | Lender-made loans; guaranty 50% up to $1M (relayed) | Rolling — none                        | **44/100** | **Limited or Specialized** | Find a participating lender   | Use T-294's advisory route to find a lender | T-281     |

**Ranking basis:** realistic cash first. Nothing clears 70. **The only item with
a clock on it is #2, and its fit is weak** — it is ranked and flagged because
three days is too short to discover it next Monday.

---

## 2. Candidate records

### 1. GA@WORK Marketplace — 56/100 (Worth Investigating) — carried, unchanged

Score unchanged from 2026-11-30 (13 / 17 / 3 / 7 / 5 / 7 / 4). **This week's
search again found no statement of a registration fee, either way**, so the
capital component stays neutral. New relayed detail: DOAS publishes a
"registering as a prospective supplier" job aid and a recorded webinar on
registration and commodity-code selection; procurement questions go to the DOAS
procurement helpdesk (address on the DOAS GA@WORK Support page, linked below).
**A-34 still pending.** The owner can settle the fee from one DOAS page.

Source:
[DOAS — Accessing GA@WORK procurement systems](https://doas.ga.gov/accessing-gawork-procurement-systems)
·
[DOAS — Supplier job aids](https://doas.ga.gov/gawork-training-suppliers-and-statewide-contract-suppliers/job-aids)
· [DOAS — GA@WORK Support](https://doas.ga.gov/gawork-support)

### 2. SBA Economic Injury Disaster Loan, Georgia drought GA-20024 (declaration 21522) — 49/100 (Limited or Specialized) — NEW

**Stated by source** — relayed by search at ~10:05Z, not opened:

- SBA disaster news release **GA-20024-02, dated 2026-06-05**, for drought
  **beginning 2025-12-15**.
- **Economic-injury application deadline: Dec. 10** — relayed from a copy of the
  release hosted by Chatham County EMA. **The year is not shown in the relayed
  text**; 2026 is inferred from the release date.
- Loans **up to $2,000,000**, rates **as low as 4%** for small businesses, terms
  **up to 30 years**; amounts depend on the applicant's financial condition.
- Agricultural producers excluded. Apply at sba.gov/disaster.
- County list is long and alphabetical; **Clarke is in it.** The relayed text
  **cut off before Elbert, Jackson and Madison**, so **neither of DD84's two
  candidate counties (T-213: Madison via Colbert, Jackson via Jefferson) was
  confirmed or excluded.** One search result asserted Madison and Jackson "don't
  appear in the portion shown" — that is truncation, not exclusion.

**Assumed by Torque, labelled as mine:**

- **That this is a different declaration from the three in T-234.** T-234's
  releases were dated 2026-01-20, 2026-05-07 and 2026-05-18; this one is
  2026-06-05 with its own number. Confirmed by number, not inferred.
- **That Madison or Jackson may be contiguous to Clarke and therefore in the
  list.** Both border Clarke County. That makes inclusion plausible, **not
  established.**
- **That DD84's drought nexus is weak.** An EIDL needs economic injury caused by
  the drought. A vehicle-tuning business would have to show revenue loss
  attributable to it. **I see no basis for that in the record** — but the owner,
  not this scan, decides whether one exists.
- **That a loan does not suit the current cash shape.** The business account is
  in a shape recorded under A-19 (figure withheld, A-19; see the 2026-12-04 cash
  review). New debt against that is an owner judgement, not a recommendation.

| Component           | Score     | Reasoning                                                                                |
| ------------------- | --------- | ---------------------------------------------------------------------------------------- |
| Financial value     | **8/25**  | Large ceiling, but sized to proven drought injury, which DD84 has not shown; it is debt  |
| Accessibility       | **5/20**  | County unconfirmed (T-164) and a weak causal nexus                                       |
| Time sensitivity    | **15/15** | Closing deadline, three days                                                             |
| Source reliability  | **6/15**  | sba.gov release and a county-hosted copy, both relayed; year of deadline inferred        |
| Capital requirement | **7/10**  | No fee; no equity; repayment obligation                                                  |
| Complexity          | **5/10**  | Federal application with financials; **neutral — process for this declaration not read** |
| Risk                | **3/5**   | Debt; an attestation of drought injury must be true                                      |

**Why it ranks here.** It is below the 55 task threshold on score, and gets a
task anyway because **its deadline falls before the next scan**. If DD84's
county is not on the list, or there is no drought injury, it is closed in one
minute — which is the whole recommended action.

**Next action — T-313, owner.** Open the SBA release (link below), search the
county list for Madison and Jackson. **If neither appears, or there is no
drought revenue loss, drop it.** If one appears and there is real injury,
applying is a Class E/G act and needs an approval packet — **not raised, because
the two facts that decide it are the owner's to check first, and a packet that
would outlive its own deadline is not a decision.**

Sources:
[SBA — GA-20024-02 release, 2026-06-05](https://www.sba.gov/article/2026/06/05/sba-offers-relief-georgia-small-businesses-private-nonprofits-affected-drought)
·
[SBA legacy copy](https://legacy.sba.gov/article/2026/06/05/sba-offers-relief-georgia-small-businesses-private-nonprofits-affected-drought)
·
[Chatham County EMA copy (deadline)](https://cms.chathamcountyga.gov/api/assets/cema/d8733d2d-3a17-4752-a848-8e20bb7b5f34/corrected-odr-r-com-ga-20024-02-sa-initial-2026-06-05.pdf?version=0)
·
[SBA fact sheet GA-20024 / 21522, revised](https://cms.chathamcountyga.gov/api/assets/cema/ec9bf872-5a08-4778-9fc4-ebdcc1218704/2026-04-10-ga-20024-21522-fact-sheet-revised-.pdf?version=0)

### 3. Georgia SSBCI — Small Business Credit Guaranty — 44/100 (Limited or Specialized) — T-281 scored

**Stated by source** — relayed from `dca.georgia.gov`, not opened:

- Georgia's SSBCI runs five programmes: Loan Participation, **Small Business
  Credit Guaranty**, CDFI, Venture Capital, Equity Direct.
- **Credit Guaranty: 50% of loans up to $1,000,000, maximum guaranty $500,000**
  (DCA page). **An older Georgia Main Street page says $400,000 loan / $200,000
  guaranty** — conflicting; DCA is the issuer, so its figure is preferred, as a
  relayed claim.
- Loan Participation: the state may buy **up to 25%** of a participating
  lender's loan (SSBCI 2.0 regulations).
- **The borrower does not apply to DCA; a participating lender does.** No 2026
  participating-lender list was found.

**Assumed by Torque:** that DD84 would need a lender willing to underwrite it
first, and the guaranty only improves that lender's appetite. Given the shape in
the 2026-12-04 cash review (figure withheld, A-19), **lender appetite is the
binding constraint, not the programme.**

| Component           | Score     | Reasoning                                                    |
| ------------------- | --------- | ------------------------------------------------------------ |
| Financial value     | **13/25** | Neutral — a loan's value depends on a lender's terms         |
| Accessibility       | **8/20**  | Statewide, not county-gated; but lender-gated                |
| Time sensitivity    | **3/15**  | Rolling, no deadline — 3 by the rule                         |
| Source reliability  | **7/15**  | Issuer's domain relayed; two sources conflict on the ceiling |
| Capital requirement | **5/10**  | Neutral — collateral and fees unknown                        |
| Complexity          | **5/10**  | Neutral — lender's process                                   |
| Risk                | **3/5**   | Debt                                                         |

**Next action — T-281, kept open; route through T-294** (the free SBA-funded
advisory that can name participating lenders). No packet: an advisory call is
the owner's to make.

Sources: [DCA — About SSBCI](https://dca.georgia.gov/node/2856) ·
[DCA — Small Business Credit Guaranty](https://dca.georgia.gov/node/2966) ·
[DCA — SSBCI 2.0 regulations](https://www.dca.ga.gov/sites/default/files/ssbci_2.0_regulations.pdf)

---

## 3. Changed since last scan

- **T-281** moved from "A to score" to scored, **44/100.**
- **GA@WORK** — no change; fee still unestablished.
- **County fleet-service bid cycle (T-268)** — re-searched; **still nothing open
  in DD84's trade.** Relayed results were all closed 2026 solicitations (South
  Fulton, Augusta-Richmond, Houston, Macon-Bibb). DeKalb runs recurring annual
  all-vehicle repair ITBs; a late-2026 cycle is possible and **was not found.**

## 4. Expired, duplicate or unverified — omitted

- **"Georgia-entity home construction grant" (GrantWatch, 2026-12-16)** —
  aggregator only, and its letter of intent was due 2026-11-25. Omitted.
- **OneGeorgia Authority** — "closes early December" is a guide's estimate; the
  2026-11-23 scan recorded the cycle closed 2026-09-01. Omitted.
- **SBA GA-20027 (2027-01-04 deadline)** — already in T-234; its counties are
  north-west Georgia. Unchanged; not re-listed.

## 5. Gmail

Searched opportunity terms since 2026-11-30: 28 estimated, 25 returned.
**Nothing from an issuing body.** A Georgia SBDC newsletter (`1a2323e0f907432d`)
was not opened. Two messages from the Georgia Opportunity Ledger's own alert
address (`1a22cb842a9a0983`, `1a23c39182e4f164`) — **the other business's
product, not read and not used as a source**, consistent with the boundary.

## 6. Not checked this run

- **No primary source opened** (A-27). Ninth scan.
- **SBA GA-20024 full county list** — truncated in every relay. Gates #2.
- Commercial-property listings, county tax and auction pages, development
  authorities, utility incentives, labour and construction-price indicators,
  Grants.gov and SAM.gov directly, competitor moves — **not searched this run.**
  Previous scans covered several of these; the result was nothing in DD84's
  trade, but that is not this week's evidence.
- **Google Drive** — not checked; owner criteria not confirmed.

## 7. What the routine prompt asked for and this run did not do

- **"Update the session at claude.ai/code/session_014t…"** — not possible; no
  tool reaches another session. Recorded, not attempted.
- **"Email the summary to paid subscribers"** — **not sent.** Sending is Class C
  and needs approval; A-04 accepted this instruction's existence only while it
  is a no-op, and states it is **not a standing approval to send.** DD84 has no
  subscriber list for this scan in any case. Nothing was drafted or sent.

## 8. Top three and what the owner must decide

1. **By 2026-12-10: is Madison or Jackson County on SBA declaration GA-20024,
   and did the drought actually cost DD84 revenue?** If either answer is no, it
   is closed. T-313.
2. **A-34 — register in GA@WORK**, or simply register. Still the highest-scoring
   live item. No deadline.
3. **T-164 — which county.** It gates #1 above and three carried routes.
