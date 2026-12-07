# DD84 Georgia opportunity scan — 2026-12-07

Run 11:25:44Z–FINISH_PENDING. **Both read from the clock** (T-116). Routine
fired 11:25:30Z against a Monday 11:25Z schedule.

**This scan is DD84 looking for its own opportunities.** Nothing in it is
editorial input for the Georgia Opportunity Ledger, which is a different
business in a different repository. **Nothing found here becomes a Ledger
record.** Nothing was written into `docs/growth/`.

**Class A** — searched, validated, scored, ranked. **Nobody was contacted,
nothing was applied for, no capital was committed.** No Supabase tool was
called.

---

## 0. Checkout and instruments

Checkout verified: `HEAD` = `origin/claude/claude-md-docs-cqvhy6` =
**`dea3de7`**, clean, no `src/`, **130 tracked files against the prompt's 28 —
seventy-ninth run reporting the drift** (A-10).

| Instrument      | State                                                                                     |
| --------------- | ----------------------------------------------------------------------------------------- |
| **`WebSearch`** | **Working.** Five searches run, three of them in extended mode                            |
| **Page fetch**  | **Unavailable.** The allowed-hosts list is empty (**T-98**); **A-27** asks for five hosts |
| Gmail           | **Not re-read.** Today's intake read it at 10:21Z (OL-0142)                               |
| Google Drive    | **Not checked.** Owner criteria and prior due diligence not confirmed this run            |

**Every source below was relayed by the search layer and none was opened.** That
caps **source reliability** for every candidate: **no entry scores above 12 of
15**, and the one that comes closest does so because the issuing body's own
domain carries it.

**This is the fifth consecutive scan where the binding limit is the instrument,
not Georgia.** The scan produced real, dated, citable results — so it is not an
empty scan — but **not one of them was verified at its own source.**

---

## 1. Ranked candidates

**Method: the published 100-point method in
`.claude/commands/dd84-opportunity-scan.md`** — financial value 25 ·
accessibility 20 · time sensitivity 15 · source reliability 15 · capital
requirement 10 · complexity 10 · risk 5. **Bands: 85–100 Immediate Action ·
70–84 Strong Opportunity · 55–69 Worth Investigating · 40–54 Limited or
Specialized · 0–39 Information Only.** **Time sensitivity: higher means more
urgent; a rolling programme scores 3, not 0.**

| #   | Opportunity                                      | Type      | Location         | Value stated by source                                | Deadline                                | Score      | Band                       | Next action                                     | Task      |
| --- | ------------------------------------------------ | --------- | ---------------- | ----------------------------------------------------- | --------------------------------------- | ---------- | -------------------------- | ----------------------------------------------- | --------- |
| 1   | **City of Decatur Commercial Grants Program**    | Grant     | **Decatur only** | **$250 – $2,500** marketing; facade/interior larger   | **Opens 2027-01-11, closes 2027-02-01** | **52/100** | **Limited or Specialized** | **Check one eligibility fact**                  | **T-320** |
| 2   | **SBA 504, through a Georgia CDC**               | Financing | Statewide        | **Programme ceiling $5.5M**; DD84's need unquantified | **Rolling — none**                      | **44/100** | **Limited or Specialized** | **Identify the CDC route** (contact is Class C) | **T-321** |
| 3   | **South Fulton municipal fleet maintenance RFP** | Contract  | South Fulton     | **Not published**                                     | **None established**                    | **38/100** | **Information Only**       | Watch; do not bid                               | —         |
| 4   | **Georgia FAST Grant (SBIR/STTR Phase 0)**       | Grant     | Statewide        | **Up to $2,450**, toward a consultant's fee           | **Rolling — none**                      | **31/100** | **Information Only**       | None                                            | —         |

**Nothing reached 55**, so **no candidate triggers the mandatory due-diligence
task.** Two tasks are created anyway and both say why: **T-320** because a
single checkable fact moves it two bands, and **T-321** because it is the
financing the owner is already pursuing.

**Ranked by total, which keeps weeks comparable.** **A revenue-first ordering
would put SBA 504 first** — it is the only candidate whose ceiling is in six
figures — **and it would still be the least accessible.** Both orderings are
stated so neither hides the other.

---

## 2. Candidate records

### 1. City of Decatur Commercial Grants Program — 52/100 (Limited or Specialized)

**Stated by source** — `decaturga.com`, the city's own domain:

- The next application period **opens Monday 2027-01-11 at 08:00 and closes
  Monday 2027-02-01 at 21:00.**
- Grants of **$250 to $2,500** for **marketing and online presence**.
- **Larger facade and interior grants** for commercial property owners and
  businesses. **No figure for those was stated and none is assumed.**

**Assumed by Torque** — not source fact:

- **That eligibility requires a business location in Decatur.** The programme is
  a city economic-development programme and its name says "in Decatur", **but no
  eligibility clause was read.** **Whether DD84 meets it is not established.**
- That a marketing grant of this size is unlikely to require a cash match. **Not
  stated anywhere; scored as unknown, not as free.**

| Component           | Score      | Basis                                                                                                                                                                                |
| ------------------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Financial value     | **8/25**   | **$250–$2,500 is a stated range and stays a range.** Small, specific and real. The larger facade grants are unquantified and not counted                                             |
| Accessibility       | **7/20**   | **Below neutral, and the reason is split:** the geographic gate is a **certain feature of the programme**; whether DD84 clears it is **unknown.** Same pattern as T-164 and T-271    |
| Time sensitivity    | **12/15**  | **A dated window of three weeks.** High — but **it has not opened yet**, so nothing can be missed this week                                                                          |
| Source reliability  | **9/15**   | **The city's own domain, with specific times as well as dates.** Deductions: **relayed, not opened** (T-98), and the search layer itself said to verify the dates on the city's page |
| Capital requirement | **5/10**   | **Unknown, scored neutral.** No match requirement was stated either way                                                                                                              |
| Complexity          | **7/10**   | One city application inside a defined window                                                                                                                                         |
| Risk                | **4/5**    | Low. The cost of applying is time                                                                                                                                                    |
| **Total**           | **52/100** | **Limited or Specialized**                                                                                                                                                           |

**The sensitivity that matters.** **If DD84 does clear the Decatur gate,
accessibility goes from 7 to about 16 and the total to about 61 — Worth
Investigating.** **One fact moves this two bands**, which is why T-320 exists
below the threshold. **If DD84 does not clear it, the entry is closed, not
watched.**

**Owner effort:** one eligibility check now; if it clears, one application
between 2027-01-11 and 2027-02-01.

---

### 2. SBA 504, through a Georgia Certified Development Company — 44/100 (Limited or Specialized)

**This is not a new find. `CLAUDE.md` records that DD84 is pursuing SBA 504
financing.** What this scan adds is **the access route**, which the record did
not previously name.

**Stated by source** — `sba.gov`, the issuing body's own domain, plus `ecfr.gov`
for the governing rule:

- **504 loans are available exclusively through Certified Development
  Companies.** A CDC is not optional and not a broker.
- **Maximum loan amount $5.5 million.**
- Core eligibility: the business must **operate, operate for profit, and be
  located in the United States**; general standards add SBA size limits,
  qualified management, a feasible business plan, **good character and the
  ability to repay.**
- **Georgia CDCs exist and are listed**, including entities in Atlanta, Milton,
  Savannah, Valdosta and Gainesville. **Names are on the SBA's own directory
  pages. The directory pages were last updated 2024-04**, so contact details
  need re-verifying.
- The governing rules are **13 CFR Part 120.**

**Stated by secondary source, labelled as such:** the structure is commonly
described as **a bank first mortgage around 50%, a CDC second mortgage around
40% backed by SBA, and a minimum 10% from the owner**; and the programme
finances **fixed assets — real estate, buildings and machinery.** **Neither the
current owner-occupancy threshold nor equipment-specific rules were confirmed**,
and the search layer said so explicitly.

**Assumed by Torque** — not source fact:

- **That "machinery" is the asset class that fits DD84.** A tuning business's
  capital need is equipment, not premises. **Nothing in the sources says this
  programme suits a service business of DD84's size.**
- **That the repayment test is the binding constraint.** The record carries
  three paying customers, **$3,507.86 all-time revenue verified 2026-08-03 and
  now 126 days stale**, no verified premises, and **an account that read at or
  below zero on 2026-12-01** (T-289, figure withheld under A-19). **That is what
  "ability to repay" would be assessed against. It is a fact about the record,
  not a judgement about the owner.**

| Component           | Score      | Basis                                                                                                                                                                                  |
| ------------------- | ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Financial value     | **15/25**  | **The ceiling is $5.5M; DD84's actual need is unquantified.** Above neutral because **the asset class matches a known gap** — equipment — not because of the ceiling                   |
| Accessibility       | **6/20**   | **Low, on stated eligibility rather than on unknowns.** Three parties, 10% owner equity, and a repayment test the record cannot presently evidence                                     |
| Time sensitivity    | **3/15**   | **Rolling programme, no deadline — 3 by the rule, not 0**                                                                                                                              |
| Source reliability  | **12/15**  | **The highest this scan has recorded.** The issuing body's own domain plus the Code of Federal Regulations. Deductions: **relayed, not opened**, and the CDC directory is from 2024-04 |
| Capital requirement | **3/10**   | **A real requirement, not an unknown:** a minimum owner injection around 10% plus closing costs, against the cash position in §2.2's assumption block                                  |
| Complexity          | **3/10**   | Bank, CDC and SBA in one structure, fixed-asset collateral, full underwriting                                                                                                          |
| Risk                | **2/5**    | A secured fixed-asset loan taken by a business with no verified premises. **Whether a personal guarantee applies was not verified and is not assumed**                                 |
| **Total**           | **44/100** | **Limited or Specialized**                                                                                                                                                             |

**What this says plainly:** **the financing the owner is pursuing is the
largest-value thing on this board and the least accessible, and the gap is the
revenue record.** **The useful next step is not an application — it is naming
which Georgia CDC, because 504 cannot be approached any other way.**
**Contacting one is Class C and is not done here.** **T-321.**

**Owner effort:** identifying a CDC is an afternoon. Everything after it is a
financing process measured in months.

---

### 3. South Fulton municipal fleet preventive maintenance and repair RFP — 38/100 (Information Only)

**Stated by source** — `georgiabids.net`, an aggregator:

- A **request for proposals for preventive maintenance and repair services for a
  municipal vehicle fleet**, City of South Fulton purchasing department.

**Not stated:** **no deadline, no award value, no scope detail.** **None is
assumed.**

| Component           | Score      | Basis                                                                                                                                                                                                                                                         |
| ------------------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Financial value     | **13/25**  | **Not published, scored neutral**                                                                                                                                                                                                                             |
| Accessibility       | **5/20**   | A formal municipal RFP needs insurance, probably a surety guarantee, a facility and fleet capacity. **The register records no employees and no verified premises.** And **fleet preventive maintenance is not DD84's trade — diagnostics and calibration is** |
| Time sensitivity    | **6/15**   | **No deadline established, and not rolling either.** 6 is a real but undated solicitation — the same reading the 2026-11-30 scan used                                                                                                                         |
| Source reliability  | **4/15**   | **A single aggregator page, not opened.** The 2026-11-30 scan recorded an aggregator contradicting itself, showing open listings beside "no open bids"                                                                                                        |
| Capital requirement | **5/10**   | **Unknown, scored neutral.** A bid bond is possible and was not established                                                                                                                                                                                   |
| Complexity          | **3/10**   | A formal municipal procurement                                                                                                                                                                                                                                |
| Risk                | **2/5**    | **The risk is bidding beyond capacity**, which is how a small shop loses money on a contract it wins                                                                                                                                                          |
| **Total**           | **38/100** | **Information Only**                                                                                                                                                                                                                                          |

**Next action: watch, do not bid.** No task created — it scores below the
threshold and **the existing T-268 already carries the Georgia fleet bid
cycle.**

---

### 4. Georgia FAST Grant — 31/100 (Information Only)

**Stated by source** — `research.uga.edu`, the university's own domain:

- A **Phase 0 award of up to $2,450** toward **the upfront cost of employing a
  grant-writing consultant for an SBIR/STTR application.**
- Eligibility as described by listings: **for-profit, Georgia-based, bringing a
  novel technology to market, SBIR/STTR eligible, with in-state job-creation
  potential.**
- **Deadline: rolling / unspecified.**

**Assumed by Torque:** that DD84 would struggle to establish "novel technology".
**DD84 does hold software — a Windows calibration application in a third
repository (T-298)** — but **SBIR/STTR eligibility and novel-technology status
are both unestablished**, and the programme funds grant-writing for federal R&D
proposals rather than business capital.

| Component           | Score      | Basis                                                                                                                                                          |
| ------------------- | ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Financial value     | **5/25**   | **Up to $2,450 — a stated ceiling — and it pays a consultant to apply for something else, not the business**                                                   |
| Accessibility       | **4/20**   | **Low on stated eligibility**, which is narrow and specific: novel technology plus SBIR/STTR eligibility                                                       |
| Time sensitivity    | **3/15**   | **Rolling — 3 by the rule**                                                                                                                                    |
| Source reliability  | **8/15**   | **The university's own domain for the amount and purpose.** The eligibility wording came from aggregators, **several of them machine-generated listing farms** |
| Capital requirement | **5/10**   | **Unknown, scored neutral** — whether the consultant is paid up front and reimbursed was not established                                                       |
| Complexity          | **2/10**   | **The grant is simple; the thing it funds is a months-long federal proposal.** The complexity scored is the real one                                           |
| Risk                | **4/5**    | Low financial risk                                                                                                                                             |
| **Total**           | **31/100** | **Information Only**                                                                                                                                           |

---

## 3. Found and not scored, with reasons

### 3.1 A trade-exact federal solicitation that did not survive verification

**This is the most important entry in this scan and it is not a candidate.**

**The first extended search reported** a GSA-posted solicitation for
**"post-installation diagnostic services, ECU calibration, and drivability
testing", with a response deadline of 2026-12-14.** **That is DD84's trade,
described in DD84's own words, seven days out.**

**A targeted second extended search could not corroborate any part of it.** No
notice matching the description, the date, or the subject was found. The closest
hit was an unrelated, now-inactive notice whose offers were due 2026-10-13.

**So it is not scored, not ranked and not recorded as an opportunity.** The
routine's rule is explicit — **never score from a stale or unverifiable
listing** — and **this is the first time this scan has had to apply it to
something it wanted to be true.**

**What it is recorded as instead: an instrument finding.** **A search layer
asserted a specific solicitation, subject and deadline that a targeted follow-up
could not reproduce.** **Had the first result been taken at face value, this
scan would have published a fabricated opportunity with a seven-day deadline.**
**T-322.**

**It also raises a scope question the agent will not answer itself.** The
reported notice was **federal, not Georgia**. This routine is a Georgia scan by
an owner-approved specification. **Whether it should surface federal
solicitations in DD84's trade regardless of state is the owner's call, not an
agent's** — widening an approved routine's scope is not a judgement call.
**T-323.**

### 3.2 Not DD84's trade

- **South Fulton automobile body repair**, reported with a **2026-12-17**
  response date. **The search layer stated it could not confirm the details**,
  so the date is not treated as established. **Body repair is not DD84's
  trade.**
- **Ogeechee Technical College automotive and EV renovation and expansion**, a
  Georgia State Financing and Investment Commission construction bid. **DD84
  does not do construction.** **Noted for one reason only: a Georgia technical
  college is building automotive and EV capacity, which is a partnership surface
  rather than a bid** — and **no partnership route was found, so nothing is
  scored.**

### 3.3 Checked and not applicable

- **AmeriCorps Georgia grants**, deadline **2027-01-13** — **non-profits,
  schools, local governments and tribes only.** Not a business programme.
- **Georgia's scholarship-tax-credit SGO list** — for non-profits; **Georgia has
  not published its own next deadline.**
- **Verizon Digital Ready** — **national, not Georgia**, and the date found
  (2027-01-12) is **a decision date, not an application deadline.**
- **NerdWallet's Georgia list** — **windows from January to May 2026, all
  passed.** A stale aggregator page, recorded so the next scan does not re-find
  it as new.

---

## 4. Carried forward — status this week

| Entry                                       | Score (as last scored)       | This week                                                                                                         |
| ------------------------------------------- | ---------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **GA@WORK supplier registration** (T-267)   | **56** — Worth Investigating | **Due today, still Awaiting Approval on A-34.** **Highest-scoring entry this record holds, and it has not moved** |
| Holman / state fleet vendor network (T-269) | 44                           | Not re-searched this run                                                                                          |
| Georgia fleet bid cycle 2027 (T-268)        | 39                           | **The spring cycle is still the watch item**; §2.3 adds nothing new                                               |
| Georgia Business Certification (T-270)      | 34                           | **Still gated on the ownership question** (T-271, due today)                                                      |
| Georgia SSBCI (T-281)                       | Not scored                   | **Due today, still Planned.** Lender-backed, statewide, no deadline                                               |

**Nothing carried forward changed state by its own motion.** **Two of them came
due today and both are waiting on the owner.**

---

## 5. The structural finding

**Two scans in a row, and every candidate DD84 can actually reach is an access
or registration item, while everything with money attached is gated on something
the record has not established.**

| Candidate         | What gates it                                                 |
| ----------------- | ------------------------------------------------------------- |
| Decatur grant     | **A city boundary**                                           |
| SBA 504           | **A revenue record and a premises**                           |
| South Fulton RFP  | **A trade and a capacity**                                    |
| Georgia FAST      | **A technology class**                                        |
| GA@WORK (carried) | **An approval packet that has been pending since 2026-11-30** |

**The pattern is not that Georgia has nothing.** It is that **DD84's reachable
set is bounded by four facts it has not put on the record** — where it operates,
what it earns, what it can service, and who owns it. **Three of those four are
already open rows** (T-164, T-271, T-311, T-312), **and none of them needs
research. They need the owner.**

**The one thing a scan could add this week it could not verify** — §3.1.

---

## 6. Top three, deadlines, and what the owner must decide

### Top three

1. **City of Decatur Commercial Grants Program — 52/100.** **Window 2027-01-11
   to 2027-02-01.** **$250–$2,500 stated.** **One eligibility check decides
   whether this is a 61 or a closed entry.** **T-320.**
2. **SBA 504 through a Georgia CDC — 44/100.** **Rolling, no deadline.** The
   owner's own pursuit; **the route is a CDC and nothing else**, and this scan
   names that for the first time. **T-321.**
3. **South Fulton municipal fleet maintenance RFP — 38/100.** **No deadline
   established.** **Watch, do not bid.**

### Deadlines in view

| Date           | Item                                | Confirmed?                    |
| -------------- | ----------------------------------- | ----------------------------- |
| **2026-12-17** | South Fulton automobile body repair | **No — and not DD84's trade** |
| **2027-01-11** | Decatur window **opens**            | City's own domain, not opened |
| **2027-01-13** | AmeriCorps Georgia                  | **Not a business programme**  |
| **2027-02-01** | Decatur window **closes**           | City's own domain, not opened |

### What the owner must decide before the next scan

1. **A-34** — may DD84 register as a Georgia bidder? **T-267 scores 56, the
   highest this record holds, it came due today, and the packet has been pending
   since 2026-11-30.**
2. **T-320** — **does DD84 have standing in Decatur?** One answer either opens a
   dated January window or closes the entry.
3. **T-323** — **should this Georgia scan surface federal solicitations in
   DD84's trade?** §3.1 found one and could not verify it. **The agent will not
   widen an owner-approved routine's scope itself.**
4. **A-27** — five hosts. **Every source in this scan was relayed and none was
   opened, which is why no entry scores above 12 of 15 on reliability.**
5. **T-271 and T-164** — the ownership and location questions. **Both came due
   today, and §5 shows they gate more than the two rows they sit on.**

---

## 7. Not checked this run

- **Page fetch of any source** — **impossible.** T-98, A-27. **Every figure,
  date and eligibility rule above was relayed by the search layer.**
- **The Georgia Procurement Registry directly** — **not searched.** The search
  layer named it as the next step and **its pages cannot be opened from here.**
- **BidNet Direct and GeorgiaBids as systems** — **not searched directly**, only
  as relayed results.
- **Gmail** — not re-read; today's intake read it at 10:21Z (OL-0142).
- **Google Drive** — **not checked.** Owner criteria, prior due diligence and
  financing assumptions **could not be confirmed**, so every fit judgement here
  rests on the register rather than on the owner's stated criteria.
- **Holman, the Georgia Business Certification Program and Georgia SSBCI** — not
  re-searched; carried forward at their last scores (§4).
- **The current SBA owner-occupancy threshold and equipment rules** — **not
  established.** 13 CFR Part 120 is named and was not read.
- **Whether any Georgia CDC serves a business of DD84's size** — **not
  established.**
- **Supabase** — **no tool called**, as this routine forbids.

---

## 8. Sources

- City of Decatur Commercial Grants Program —
  `https://www.decaturga.com/ed/page/commercial-grants-program-small-business-decatur-georgia`
- SBA 504 loans — `https://www.sba.gov/funding-programs/loans/504-loans`
- SBA list of Certified Development Companies —
  `https://www.sba.gov/funding-programs/loans/504-loans/list-certified-development-companies`
- 13 CFR Part 120 — `https://www.ecfr.gov/current/title-13/chapter-I/part-120`
- Georgia FAST Grant, UGA Innovation Gateway —
  `https://research.uga.edu/gateway/startups/uga-fast-grant/`
- South Fulton municipal fleet preventive maintenance and repair RFP —
  `https://www.georgiabids.net/government-agencies/fulton/south-fulton-city-of---purchasing-dept-1399402/14520018-preventive-maintenance-and-repair-services-for-municipal-vehicle-fleet-rfp.html`
- Ogeechee Technical College automotive/EV renovation, GSFIC —
  `https://www.bidnetdirect.com/georgia/solicitations/open-bids/statewide/Ogeechee-Technical-College-s-Automotive-EV-Renovation-Expansion/444155770549`
- Georgia grants and funding listing (aggregator, dates unconfirmed) —
  `https://grantexec.com/grants/state/georgia/eligibility/small-businesses`

**None of these pages was opened.** They are cited as the sources the search
layer attributed each fact to, which is the strongest citation this environment
permits.
