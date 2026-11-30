# DD84 Georgia opportunity scan — 2026-11-30

Run 11:28:34Z–12:00:50Z. Routine fired 11:26:06Z against an 11:25Z schedule.
**Both times read from the clock** (T-116).

**Class A.** Nobody was contacted, nothing was applied for, no capital was
committed. **No `mcp__Supabase__*` tool was called** — a flat prohibition for
this routine.

**This scan is DD84 looking for its own opportunities.** Nothing in it is
editorial input for the Georgia Opportunity Ledger, which is a different
business in a different repository.

**Scoring method — the published 100-point method from the command file, named
so scores stay comparable:** financial value 25 · accessibility 20 · time
sensitivity 15 · source reliability 15 · capital requirement 10 · complexity 10
· risk 5. Bands: 85–100 Immediate Action · 70–84 Strong Opportunity · 55–69
Worth Investigating · 40–54 Limited or Specialized · 0–39 Information Only.
**Time sensitivity is higher-means-more-urgent**, and a rolling programme scores
**3 rather than 0**. Scores from 2026-11-02 and earlier are not comparable on
that axis.

**Since:** the 2026-11-23 scan (OL-0121).

---

## 0. Checkout and instruments

`HEAD` = `origin/claude/claude-md-docs-cqvhy6` = **`a2e5d11`**, clean, no
`src/`, **118 tracked files against the prompt's 28 — sixty-seventh run
reporting the drift** (A-10).

**A worker restart hit this run at about 11:35Z**, before anything was written.
The checkout was re-verified at 11:49:51Z and was unchanged. **A skeleton was
then committed at `2a3d25c` with the first four searches captured**, because by
that point the research was the product a second restart would have destroyed
(T-259, extending OL-0050).

**Instrument limit, re-read live this run rather than carried forward.**
`get_environment` returned:

```
network: { "type": "limited", "allow_mcp_servers": true,
           "allow_package_managers": true, "allowed_hosts": [] }
```

**The allowed-hosts list is still empty. A-27 is twenty days pending.**
`WebSearch` works; **no public page can be opened from this container.**

**This is the eighth consecutive scan to open no primary source.**

**A-27 was not re-proposed.** That packet's own text records that the previous
run deliberately chose a packet over an `update_environment` card because "this
routine fires unattended, and an approval card shown to nobody is not a
decision." That reasoning still holds, so re-proposing would have put a second
card in front of nobody.

**One thing changed in how this limit bites, and it is worth stating.** Twice
this run the search layer returned content it attributed to **the issuing body's
own domain** rather than to an aggregator — `georgiasownfoundation.org` for
§3.1, several `doas.ga.gov` documents for §2.1. **That is better evidence than
eight weeks of aggregator summaries, and it is still not a page this session
opened.** It is scored as relayed, not as read.

---

## 1. Ranked candidates

| #   | Opportunity                                                      | Type            | County / scope    | Value                                       | Deadline                              | Score      | Band                       | Owner effort                           | Next action                               | Task      |
| --- | ---------------------------------------------------------------- | --------------- | ----------------- | ------------------------------------------- | ------------------------------------- | ---------- | -------------------------- | -------------------------------------- | ----------------------------------------- | --------- |
| 1   | **GA@WORK Marketplace supplier registration + NIGP bid notices** | Revenue access  | **Statewide**     | **Not quantified — access, not an award**   | **Rolling — none**                    | **56/100** | **Worth Investigating**    | One online registration                | **Confirm the fee, then register (A-34)** | **T-267** |
| 2   | **Holman / state fleet vendor network**                          | Revenue channel | Statewide + local | **Unknown — per-job purchase orders**       | **Rolling — none**                    | **44/100** | **Limited or Specialized** | Find the enrolment route at all        | Identify an enrolment page                | **T-269** |
| 3   | **Georgia county and city fleet-service bid cycle, 2027**        | Contract        | Multiple counties | **Not published; one was 1 yr + 4 options** | **None yet — 2026 cycle ran Apr–Aug** | **39/100** | **Information Only**       | A formal bid, plus capacity DD84 lacks | Watch for the spring cycle                | **T-268** |
| 4   | **Georgia Business Certification Program**                       | Certification   | Statewide         | **No price preference established**         | **Rolling — none**                    | **34/100** | **Information Only**       | Two-stage certification                | **Answer the ownership question first**   | **T-270** |

**Four candidates, one clears "Worth Investigating" — and that one is the
highest-scoring live entry this board has ever carried**, by a single point over
T-191's 55. **Source reliability is capped well under half on every entry**,
deliberately, because no issuing page was opened.

**The ranking is not the finding this week. §6 is.**

---

## 2. Candidate records

### 1. GA@WORK Marketplace for Suppliers — registration and NIGP bid notices — 56/100 (Worth Investigating)

| Component           | Score     | Reasoning                                                                                                                                                                                                                                                                                     |
| ------------------- | --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Financial value     | **13/25** | **Unknown, scored neutral, not zero.** This is access to a notice stream and a below-threshold buying channel, **not a cash award.** Seven solicitations in DD84's trade appeared in Georgia in 2026 (§2.3); the value of seeing the next ones is real and unquantified                       |
| Accessibility       | **17/20** | **Open to any business, including one that has never sold to the state** — that is the "bidder" category. Small-business status is **self-designated** on the form. **Georgia domicile is not required.** **Not gated on T-164**                                                              |
| Time sensitivity    | **3/15**  | **Rolling, no deadline — 3 by the rule, not 0.** See §2.3 for why timing still matters                                                                                                                                                                                                        |
| Source reliability  | **7/15**  | **Several `doas.ga.gov` pages and a dated 2026-07 DOAS announcement and webinar, plus `sao.georgia.gov`** — the issuing body's own domain, internally consistent, with a stated go-live date. **Relayed by the search layer; none opened.** Higher than any prior candidate, still under half |
| Capital requirement | **5/10**  | **Fee unknown, scored neutral.** **No official DOAS statement either way was found**, and one third-party guide says the official pages it reviewed state no fee. **Not scored as free**                                                                                                      |
| Complexity          | **7/10**  | An online registration plus NIGP code selection. **An E-Verify requirement for vendors exists and was not examined**                                                                                                                                                                          |
| Risk                | **4/5**   | Registering commits no capital and creates no obligation to bid                                                                                                                                                                                                                               |

**Stated by source** — relayed from `doas.ga.gov` and `sao.georgia.gov`, read
via search at approximately 11:52Z:

- **GA@WORK Marketplace for Suppliers replaces Team Georgia Marketplace** as the
  state's bidder registration portal, and **went live 2026-07-01**.
- It provides **online bidder registration, access to DOAS' Business
  Certification Program, bidding, and access to awarded contracts.**
- **Two categories.** A company that has received a purchase order, remittance
  or state contract registers as a **supplier**; one that has never done
  business with Georgia registers as a **bidder**.
- **Self-designation.** The registration form asks which categories apply —
  **Small Business**, Women-Owned, **Georgia Resident** — and the applicant
  checks all that apply.
- **Out-of-state firms may register**; Georgia basing is not required.
- **"Georgia Resident Business"** means maintaining a place of business in
  Georgia **for at least one year**.
- **The notice mechanism, and the most important sentence in this scan:** "you
  will receive bid notices from the Georgia Procurement Registry **based on the
  NIGP Code(s) you have selected in your supplier profile.**"
- **Below-threshold channel:** for purchases **under the $25,000 bidding
  threshold**, entities are **encouraged to use small businesses.**
- A **DOAS "Vendor Enrollment Guide" dated 2026-07** exists and **was not
  opened.**
- Support routes (a procurement helpdesk address and a main switchboard) are
  published on the DOAS procurement page. **Not transcribed here** — the page is
  linked in §9 and the owner can read them there.

**Assumed by Torque, labelled as mine:**

- **That DD84 registers as a "bidder", not a "supplier".** The record shows no
  state purchase order or contract. **What would confirm it:** the owner knowing
  of no prior state sale.
- **That DD84 can truthfully self-designate as a Small Business.** Almost
  certainly true at $3,507.86 of all-time revenue, **but DOAS's own size
  threshold was not found**, so this is an inference.
- **That "Georgia Resident Business" is satisfiable.** DD84 collects Georgia
  state and county sales tax, which implies a Georgia place of business — **but
  the one-year test and the premises itself are not established in this
  record**, and T-164 says no location is on file.
- **That registration is reversible and low-consequence.** Nothing found
  contradicts it; nothing found confirms it either.

**Why it ranks here.** It is the first candidate in eight scans that **is not
gated on the unanswered county question**, needs no capital that has been
established, carries no deadline to miss, and attaches to DD84's actual trade
rather than to a grant theme it has to be argued into. It scores 56 rather than
70 because **its value is access rather than money**, because the **fee is
genuinely unknown**, and because **no page was opened.** Those three caps are
the honest ones; removing any of them would be inventing a fact.

**Next action — T-267.** Confirm the fee and the registration requirements from
the DOAS vendor enrolment guide, then register. **Proceeding needs a packet —
A-34**, because registering is an application to a state system (Class C/E).
**The owner can settle the fee question himself faster than this session can**:
one page, two minutes, and it removes the only cap on this score that a decision
could remove.

### 2. Holman / the state's fleet vendor network — 44/100 (Limited or Specialized)

| Component           | Score     | Reasoning                                                                                                                                                                                                               |
| ------------------- | --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Financial value     | **13/25** | **Unknown, scored neutral.** Network vendor work is authorised per purchase order, which **suits a specialist without service bays better than a fleet contract does** — but no figure was published                    |
| Accessibility       | **10/20** | **Completely unestablished, scored neutral.** No enrolment criteria and no application route were found. Holman's own material says vendors are vetted, monitored, and "restricted or replaced" if they miss standards  |
| Time sensitivity    | **3/15**  | Rolling, no deadline — 3 by the rule                                                                                                                                                                                    |
| Source reliability  | **4/15**  | Holman's own site relayed, a tyre retailer's vendor guide, trade press. **No enrolment page found at all**, and a Georgia state vendor document **conflates Holman with Element Fleet Management, a different company** |
| Capital requirement | **5/10**  | **Unknown, scored neutral**                                                                                                                                                                                             |
| Complexity          | **5/10**  | **Unknown vetting process, scored neutral**                                                                                                                                                                             |
| Risk                | **4/5**   | An enquiry commits nothing                                                                                                                                                                                              |

**Stated by source** — relayed via search at approximately 12:00Z:

- **For state vehicles outside the Athens area, the State of Georgia has
  contracted with Holman (formerly ARI)** for automotive service and repair
  (University of Georgia Facilities Management page).
- **More than 25 state agencies and CSBs use the state maintenance program**,
  and **local governments can also use it.**
- Vendors use Holman's **Partner Connect** tool to open and close purchase
  orders and obtain authorisations.
- Holman's material notes that **a shop servicing sedans may lack the equipment
  or certifications for medium-duty, heavy-duty or specialty vocational
  assets.**

**Assumed by Torque, labelled as mine:**

- **That this may be the right door and the bid registry the wrong one.** If
  state vehicle service is channelled through a fleet-management intermediary,
  then "win a state fleet contract" is the wrong question and "become a network
  vendor" is the right one. **This is an inference from two sources and is not
  established.** What would confirm it: Holman's own vendor enrolment page,
  which was not found.
- **That per-PO work fits DD84's shape better than a maintenance contract
  does.** DD84 has no employees on record and no verified premises; a job-by-job
  authorisation model needs neither a bid nor a bay count. **My reasoning, not a
  source's.**

**Why it ranks here.** It is the most interesting strategic finding in the scan
and the least substantiated. **Scored at 44 because three components are honest
neutrals**, and a neutral is a claim of ignorance, not of quality. **T-269.**

### 3. The Georgia county and city fleet-service bid cycle — 39/100 (Information Only)

| Component           | Score     | Reasoning                                                                                                                                                                                                                                           |
| ------------------- | --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Financial value     | **13/25** | **Unknown, scored neutral.** No award value was published in any result. One scope was **one year plus up to four option years**                                                                                                                    |
| Accessibility       | **6/20**  | **Low, and not for lack of information.** A formal bid needs insurance, probably a surety guarantee, and a facility. **DD84 has no employees on record and no verified premises**, and full fleet maintenance is not its trade — **diagnostics is** |
| Time sensitivity    | **6/15**  | **Neither a dated close nor an evergreen programme.** The 2026 cycle ran **April to August**; the season is identifiable and **no 2027 date is published**. 6 reflects a known season with no date to miss yet                                      |
| Source reliability  | **5/15**  | Seven solicitations across **three independent aggregators** with consistent closed dates — but **all aggregators**, none opened, and **one contradicted itself**, showing open listings beside "there are no open bids at this time"               |
| Capital requirement | **3/10**  | **High and genuine.** Performing would need facility and staff investment                                                                                                                                                                           |
| Complexity          | **3/10**  | **High.** Formal public bidding                                                                                                                                                                                                                     |
| Risk                | **3/5**   | Bidding risks little; **winning beyond capacity is the real risk**                                                                                                                                                                                  |

**Stated by source** — every Georgia public-sector vehicle-service solicitation
found, with its closing date. **All of them are closed.**

| Entity                              | Scope                                              | Closed         |
| ----------------------------------- | -------------------------------------------------- | -------------- |
| Houston County                      | Fleet vehicle maintenance                          | **2026-04-10** |
| State of Georgia (40300-DAS0000179) | GPS telematics                                     | **2026-04-23** |
| City of South Fulton                | **Light-duty fleet maintenance, diagnostics**      | **2026-04-24** |
| City of South Fulton                | Fire Rescue heavy-duty                             | **2026-04-30** |
| City of Atlanta                     | Tyre supply, repair, retreading                    | **2026-05-08** |
| City of South Fulton (#26-25)       | Fleet collision and body shop                      | **2026-05-28** |
| Atlanta Fire Rescue                 | EMS inspection, **diagnostic**, repair             | **2026-05-29** |
| Augusta-Richmond County (#26-225)   | Fleet maintenance and repair, **1 yr + 4 options** | **2026-06-03** |
| City of Atlanta                     | Fleet vehicle glass repair and tinting             | **2026-06-18** |
| Macon-Bibb (26-050-LH / 26-051-LH)  | Fleet management / tracking                        | **2026-08-06** |

**Three separate searches across three different aggregators returned nothing
open in DD84's trade.** Also found: **Athens-Clarke County runs its fleet
maintenance in-house** — preventive maintenance, fuel, corrective maintenance,
accident repair, tyres — so it is **not a customer for this work**, which
matters because Colbert is adjacent to it. **No Jackson County or Madison County
fleet solicitation was found at all.**

**Assumed by Torque, labelled as mine:** that this cycle **recurs annually** and
that a comparable set will post in spring 2027. **Ten solicitations clustered in
one five-month window is a pattern, not a proof**; what would confirm it is the
2025 equivalents, which were not searched.

**Why it ranks here.** **39 is one point below the Limited or Specialized band**
and the brief says so rather than rounding it up. It is low because **DD84
probably cannot perform the work it describes** — not because the work is not
there. The honest version of this candidate is the **diagnostics** line inside
two of those solicitations, not the fleet maintenance around it. **T-268.**

### 4. Georgia Business Certification Program — 34/100 (Information Only)

| Component           | Score    | Reasoning                                                                                                                                                                                   |
| ------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Financial value     | **7/25** | Stated benefits are **subcontracting opportunities, networking, educational resources and coaching**. **No price preference was established**                                               |
| Accessibility       | **6/20** | **Minority-, women- and veteran-owned only**, Georgia-domiciled, **and it requires prior approval from one of six partner certifiers.** **DD84's ownership demographics are not on record** |
| Time sensitivity    | **3/15** | Rolling, no deadline                                                                                                                                                                        |
| Source reliability  | **7/15** | A DOAS FAQ, a DOAS how-to page, a Governor's-office notice and a statutory citation — **issuer's own domain, consistent, none opened**                                                      |
| Capital requirement | **5/10** | **Unknown, scored neutral.** No fee found; **tax returns are required** to verify size                                                                                                      |
| Complexity          | **4/10** | **Two stages** — partner certifier, then DOAS — and document-heavy                                                                                                                          |
| Risk                | **2/5**  | See the assumption below                                                                                                                                                                    |

**Stated by source** — relayed from `doas.ga.gov`:

- The programme is for **Georgia-based minority-owned, women-owned and
  veteran-owned businesses.** **It is not a general small-business
  certification.**
- Applicants must **first be certified by one of DOAS's six certifying partner
  organizations**, among them GDOT, the Georgia Minority Supplier Development
  Council and the SBA.
- Businesses must be **Georgia-domiciled**; for "small" certifications **tax
  returns are used to verify size.**
- The statutory definition requires at least **51% ownership and control**,
  domicile in the state, and **"paying all taxes duly assessed."**
- **Bid preference is not established.** DOAS material does not state one; one
  guide says Georgia does not run a bid-preference certification programme the
  way some states do; another says the relevant programme applies **no mandatory
  price preference.** Claims that Georgia law prefers veteran-owned small
  businesses came from sources the search layer itself called **less
  authoritative and unsourced.**

**Assumed by Torque, labelled as mine:**

- **That eligibility here is unknown rather than negative.** **DD84's ownership
  demographics are not in this record and I did not infer them.** The owner
  knows the answer in a second; nothing else can.
- **One risk worth naming before anyone applies.** The statute's **"paying all
  taxes duly assessed"** sits beside something this record already flags:
  `ventures.md` says DD84 charged Georgia state and county sales tax and that
  **nothing in the record says it has registered for or remitted it.** **That is
  not an allegation — it is an unverified gap in our own file**, and an
  application that attests to tax compliance is the wrong place to discover it.
  **Settle the sales-tax position before certifying anything.**

**Why it ranks here.** The most restrictive candidate found, with the least
established benefit. **Recorded so it is not mistaken for the registration in
§2.1, which is open to anyone and is a different thing entirely. T-270.**

---

## 3. Changed since last scan

### 3.1 T-194 is resolved — and it corrects this morning's own daily brief

**Last week's scan recommended withdrawing "Georgia's Own Foundation Grant" and
could not prove it. This week the search layer relayed the foundation's own
page.**

| 2026-11-23 said                                                     | 2026-11-30, relayed from `georgiasownfoundation.org`                                                                        |
| ------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Sources disagree on value: **$1,000–$10,000** vs **$200–$5,000**    | **"up to, but not to exceed $10,000"**                                                                                      |
| One aggregator says the 2026-11-30 deadline is **stale from 2025**  | **Applications accepted April 1 – November 30 _each year_**, cutoff **midnight 11-30**                                      |
| Looks nonprofit-only; **85% youth mission** from a secondary source | **"At least 85% of the Foundation's grants must fall within our mission of empowering local youth"** — from the issuer      |
| Unverifiable                                                        | **Online portal only** — emailed, mailed and faxed submissions are not considered. Reviewed in **Q1 of the following year** |

**The apparent date conflict dissolves: both prior readings had the date right
and the year wrong, because the window recurs annually.** Instrumentl still
lists **2026-12-01**; the issuer's own midnight-11-30 cutoff is controlling.

**T-235's withdrawal recommendation stands and is now properly evidenced.** DD84
is an LLC, not a nonprofit, and runs no youth programme.

> **And this corrects a claim I published 37 minutes earlier.** This morning's
> daily brief led on "two pending packets with dated losses", the first being
> that **A-27's twenty-day delay left T-194's grant closing today unverified.**
> **It is now verified, and the grant was never available to DD84.** So **the
> cost of A-27 on T-194 was twenty days of not knowing — not a lost grant.** The
> A-17 half of that argument is untouched: a verified phone number is still half
> the remedy for an account closing 2026-12-06. **The packet-delay finding is
> real and one of its two examples was weaker than I stated.**

### 3.2 The Georgia Green Energy Expansion Grant is probably not a real programme

Last week it was **unscoreable** because a single aggregator listed a 2026-12-01
deadline **and also said the application period was closed.** This week:

- **No official source for it exists** in any result.
- **Two GrantedAI listings for the same grant name give different sponsors** —
  one "State of Georgia", one an undisclosed "SME Fund Finder".
- **GEFA's real Georgia Energy Grant Program is a different programme**, its
  application period is **closed**, and its eligible applicants are **state
  agencies and local governments, not small businesses.**

**Recorded as not substantiated.** **That is two aggregator-only "grants"
discarded in two weeks**, which is the clearest available argument that
aggregator listings are not a source.

---

## 4. Found and not scored, with reasons

- **Decatur, GA commercial grants** — a real, dated programme: window **opens
  2027-01-11 08:00, closes 2027-02-01 21:00**; facade and interior
  **$2,500–$10,000**, marketing **$250–$2,500**. **Not scored: City of Decatur
  only**, and DD84's two candidate sites are Colbert and Jefferson. **Recorded
  with its dates because if the premises were in Decatur this would be live.**
- **Galaxy Grant (Hidden Star)** — national, **$3,500**, deadline
  **2027-01-31**, open to women and minority business owners. **Not scored:
  DD84's ownership demographics are not on record** — the same unknown that
  gates §2.4.
- **Verizon Small Business Digital Ready** — national; applications reviewed
  monthly **through December 2026**, all decisions by **2027-01-12**. **Not
  scored: not a Georgia programme**, and the next round's terms are not stated.
- **Invest Atlanta Small Business Improvement Grant** — 2026 cycle closed. The
  source's "opens September, closes early December" is **explicitly an estimate,
  not a confirmed date.** Atlanta city limits; **not scored on geography**, as
  last week.
- **Hurricane Helene Block Grant** — closed. **USDA Rural Business Development**
  — 2026 passed, next cycle "expected spring", undated.
- **The "Innovative Startups Acceleration Program"** with a 2026-12-31 deadline
  is run by **the country of Georgia, not the state.** Worth naming because it
  will keep surfacing in these searches.
- **Everything from `grantedai.com`, `grantwatch.com`, `instrumentl.com`,
  `thegrantportal.com` and similar** — aggregators. §3.2 is this week's
  demonstration of why.

---

## 5. Carried forward — status this week

| Entry                                         | Last score | Status today                                                                            |
| --------------------------------------------- | ---------- | --------------------------------------------------------------------------------------- |
| **JDA Turntable Revolving Loan Fund** (T-191) | **55/100** | **Unchanged — and displaced from first place by one point.** Still gated on T-164       |
| **SBA drought EIDL** (T-234)                  | 46/100     | **Unchanged.** Still gated on T-164; no SBA release could be opened this week either    |
| **Quick Start, TCSG** (T-236)                 | 38/100     | **Unchanged.** Still no employees on record                                             |
| **Georgia's Own Foundation Grant** (T-194)    | 53/100     | **Withdrawn — §3.1, now evidenced from the issuer.** Closes midnight tonight regardless |
| **TCSG apprenticeship employer incentive**    | 36/100     | Unchanged                                                                               |

---

## 6. The structural finding — the method, not the market

**The trigger prompt says an empty scan is a finding about the scan. This scan
is not empty, and it still produced a finding about the scan.**

Three things in this run fit together:

1. **Ten Georgia public-sector vehicle-service solicitations were found and
   every single one has closed** (§2.3). The whole 2026 cycle is gone.
2. **The mechanism by which DD84 would have known is explicit**: bid notices
   come from the Georgia Procurement Registry **based on the NIGP codes selected
   in a supplier profile.** DD84 has no supplier profile, so it receives no
   notices.
3. **The search layer said as much directly** — a December closing date "would
   likely appear there rather than in a general web index."

**So for eight weeks this routine has been approximating, by web search, a
notice stream the State of Georgia would send DD84 directly.** The evidence that
the approximation fails is this brief's own §2.3: ten solicitations in DD84's
trade, each found only after it closed.

**This reframes A-27 without weakening it.** A-27 asks for five hosts so the
scan can _read_ the pages it finds. **The registration finding is a different
fix: get DD84 onto the list so that the opportunities arrive instead of being
hunted.** Both are worth having. **Only one of them is free of this session
entirely** — the owner can register without any agent, any host allowance, or
any packet being answered.

**A second gate appeared this week, alongside the county question.** T-164's
county gates the JDA loan, the SBA EIDL and the Rural Zone work. **DD84's
ownership demographics now gate the Business Certification Program and the
Galaxy Grant.** Neither gate is research. **Both are facts the owner already
knows and neither is on record.**

---

## 7. Approval packet raised

**A-34 — authorise registration in GA@WORK Marketplace for Suppliers.** Raised
because the command file stops this routine at any application to an external
body, and registering is one. **This makes sixteen pending packets**, and the
brief says so rather than presenting a sixteenth as routine.

**Why this one is unlike the fifteen:** it commits no capital that has been
established, creates no customer-facing act, is reversible, and **the single
unknown blocking it — the fee — is one page the owner can read himself.** Full
packet in `APPROVALS.md`.

---

## 8. Not checked this run

- **No primary source was opened. Eighth consecutive scan.** A-27, twenty days
  pending. Two candidates this week were sourced from the issuer's own domain
  **via the search layer**, which is better evidence and is still not a read
  page.
- **The DOAS "Vendor Enrollment Guide" (2026-07)** — surfaced and not opened.
  **It very likely contains the fee and the exact registration steps**, which is
  the one fact that caps §2.1's score.
- **Holman's vendor enrolment route** — **not found at all**, not merely
  unopened.
- **The Georgia Procurement Registry itself** — cannot be queried from here.
  That is §6.
- **DOAS's own small-business size threshold** — not found, so §2.1's
  self-designation is an inference.
- **Gmail** — **not independently re-read.** Today's intake read the mailbox at
  10:21Z (OL-0130) and **its brief contains no instance of grant, opportunity,
  RFP, procurement, funding or solicitation across 326 lines**, checked with a
  control term to prove the search worked rather than reporting an empty grep as
  absence (T-254). **Stated as cited, not as independently searched.**
- **Google Drive** — not checked. **Owner criteria and prior due-diligence
  assumptions could not be confirmed**, which the command file requires saying.
- **DD84's ownership demographics** — not on record; gates two entries.
- **DD84's sales-tax registration and remittance position** — not established in
  this record, and relevant to §2.4's statutory attestation.
- **The 2025 solicitation cycle** — not searched, so §2.3's annual-recurrence
  assumption is unconfirmed.
- **Jackson and Madison County purchasing pages** — no fleet solicitation found
  for either; neither county's own portal could be opened.

---

## 9. Top three, deadlines, and what the owner must decide

1. **GA@WORK Marketplace supplier registration — 56/100, Worth Investigating.**
   **No deadline.** The highest-scoring live entry on this board and **the first
   in eight scans not gated on the county question.** Next action: confirm the
   fee, then register. **A-34.**
2. **Holman / the state fleet vendor network — 44/100.** **No deadline.**
   Possibly the actual door to state vehicle work, and **its enrolment route was
   not found.** Next action: identify an enrolment page. **T-269.**
3. **The county fleet-service bid cycle — 39/100, Information Only.** **No
   current deadline; the 2026 cycle ran April to August and is entirely gone.**
   Next action: watch for spring 2027. **T-268.**

**Decisions needed before the next scan:**

1. **Which county is DD84's site in — Madison or Jackson?** **Unchanged from
   last week and still the single highest-leverage answer on this board.** Not
   researched; decided. It gates three funding routes and excludes two more on
   geography. T-164 is Critical and **eighteen days past due**.
2. **A-34 — authorise the supplier registration**, or simply register. **This is
   the only item in this scan that produces revenue access rather than another
   application to a funding programme.**
3. **DD84's ownership demographics** — the new gate. One sentence from the owner
   closes or opens two entries.
4. **A-27** — eight scans, no opened source, two candidates withdrawn for want
   of a page fetch. **§6 argues the registration matters more**; A-27 still
   decides whether this routine can validate anything it finds.
5. **Settle the sales-tax position before any certification application**
   (§2.4). Not an allegation — a gap in our own file that an attestation would
   expose.

---

## 10. Sources

- [DOAS, Suppliers and Statewide Contract Suppliers (GA@WORK)](https://doas.ga.gov/state-purchasing/gawork-procurement-resources/suppliers-and-statewide-contract-suppliers)
- [DOAS, Getting Started as a Supplier](https://doas.ga.gov/state-purchasing/getting-started-supplier)
- [DOAS, How to Get a Contract With the State](https://www.doas.ga.gov/state-purchasing/how-to/how-to-get-a-contract-with-the-state)
- [DOAS, Supplier Registration for Bid Notices](https://doas.ga.gov/state-purchasing/supplier-registration-bid-notices)
- [DOAS, GA@WORK Support](https://doas.ga.gov/gawork/support)
- [DOAS, GPM Updates for GA@WORK Implementation, 2026-07-08](https://doas.ga.gov/sites/default/files/2026-07/GPM%20Webinar%20for%20GA@WORK%20Updates%20070726%20FINAL.pdf)
- [DOAS, Vendor Enrollment Guide, 2026-07](https://doas.ga.gov/sites/default/files/2026-07/Vendor%20Enrollment%20Guide.pdf)
- [DOAS, Business Certification FAQ](https://doas.ga.gov/sites/default/files/2024-01/SBSD%20Initiative%20Business%20Certification%20FAQ%20Updated%2001-19-24.pdf)
- [DOAS, How to Get Certified](https://doas.ga.gov/state-purchasing/how-to/how-to-get-certified-as-a-minority-business-enterprise)
- [DOAS, Office of Fleet Management maintenance program overview](https://doas.ga.gov/fleet-management/events/maintenance-program-overview)
- [State Accounting Office, Supplier Self-Service Portals](https://sao.georgia.gov/supplier-self-service-portals)
- [Georgia's Own Foundation, Grants](https://georgiasownfoundation.org/grants/)
- [Georgia's Own Foundation, Grant Application](https://georgiasownfoundation.org/grant-application/)
- [UGA Facilities Management, automotive service outside Athens](https://fmd.uga.edu/departments/automotive/maintenance-outside-athens/)
- [Athens-Clarke County, Fleet Management](https://accgov.com/7112/Fleet-Management)
- [Augusta-Richmond County, fleet asset maintenance and repair](https://samsearch.co/gov-explore/sled/fleet-asset-maintenance-and-repair-services/529760)
- [City of South Fulton, light-duty vehicle maintenance](https://samsearch.co/gov-explore/sled/light-duty-vehicle-maintenance-full-line-repair-services/PE-66020-NONST-2026-000000086)
- [Macon-Bibb, fleet management services RFP](https://www.maconbibb.us/wp-content/uploads/2026/07/26-050-LH-Fleet-Management-Services.pdf)
- [GEFA, Georgia Energy Grant Program](https://gefa.georgia.gov/node/14336)
- [City of Decatur, commercial grants program](https://www.decaturga.com/ed/page/commercial-grants-program-small-business-decatur-georgia)
- [BidNet Direct, Georgia](https://www.bidnetdirect.com/georgia)
- [Holman, fleet management](https://www.holman.com/?p=73)

**Every URL above was returned by search and none was opened.** They are cited
so the owner can read what this session cannot.
