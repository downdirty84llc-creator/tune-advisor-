# DD84 Georgia opportunity scan — 2026-12-21

Routine fired 11:25:29Z. Run started 11:25:46Z, read from the clock (T-116).

Checkout verified: `HEAD` = `origin/claude/claude-md-docs-cqvhy6` = `bb2eff3`,
clean, no `src/`. **153 tracked files against the prompt's 28.**

Previous scan: **2026-12-14.** Deduplicated against `TASK-REGISTER.md` and every
prior scan brief in this repository, **which is the whole universe this routine
knows** — no database was queried and **no `mcp__Supabase__*` tool was called.**

**Class A. Nobody was contacted, nothing was applied for, nothing was
committed.** Nothing written into `docs/growth/`.

**Scoring method: the published 100-point method in
`.claude/commands/dd84-opportunity-scan.md`** — financial value 25 ·
accessibility 20 · time sensitivity 15 · source reliability 15 · capital
requirement 10 · complexity 10 · risk 5. Bands as recovered 2026-11-09. **Time
sensitivity reads "higher means more urgent", so a rolling programme scores 3 of
15, not high** — scores from 2026-11-02 and earlier are not comparable on that
axis.

---

## 1. The constraint that shapes this entire scan

### Primary-source validation was impossible this run

**This routine's own procedure says: "Fetch the primary source… A deadline from
a secondary source is an assumption."**

**Three official hosts were refused by this session's network policy**, each
returning HTTP 403 at the proxy with "this session's network settings don't
allow this host":

| Host                                           | What it carries                                                                 |
| ---------------------------------------------- | ------------------------------------------------------------------------------- |
| `www.sba.gov`                                  | The 504 programme's own page                                                    |
| A Georgia certified development company's site | Its own eligibility terms — **host withheld, T-256**                            |
| `accgov.com`                                   | **Athens-Clarke County — the host carrying the highest-ranked local candidate** |

**So by this routine's own definition, every deadline and every threshold in
this brief is an assumption, not source fact.** That is stated once here and
carried into every `Source reliability` score below rather than quietly ignored.

**`accgov.com` is the same host that failed at DNS earlier in this session**,
and it is the one holding the loan programme DD84 is closest to qualifying for.
**A-27 has been pending on exactly this; the case for it is no longer
theoretical.** T-400.

### Every local candidate is gated on one unanswered question

**T-164 — "No location on record" — is Critical and Awaiting Owner, and it gates
T-191**, the $25,000 local loan. Both Athens-Clarke County programmes below
require the business to be **located in and licensed in Athens-Clarke County**.

**Five consecutive scans have now surfaced the same local candidates** (11-16,
11-23, 11-30, 12-14, today). **The scan is not short of opportunities. The
record is short of one fact about DD84**, and until it has it, nothing local can
advance however it scores.

---

## 2. Ranked candidates

| #   | Candidate                                            | Score                 | Band                   | Gated on     |
| --- | ---------------------------------------------------- | --------------------- | ---------------------- | ------------ |
| 1   | **Georgia state fleet maintenance vendor enrolment** | **54/100**            | Limited or Specialized | Industry fit |
| 2   | JDA Turntable Revolving Loan Fund                    | **duplicate — T-191** | —                      | **T-164**    |
| 3   | ACC Revolving Loan Fund                              | **duplicate**         | —                      | **T-164**    |

---

## 3. Candidate records

### 1. Georgia state fleet maintenance vendor enrolment — 54/100 (Limited or Specialized)

**This is the scan's one real result, and it is a correction rather than a
discovery.**

**Stated by source:**

- The Office of Fleet Management within the Georgia Department of Administrative
  Services **has partnered with Element Fleet Management Company** to manage the
  state's fleet of state-owned vehicles.
- To perform maintenance or repairs on state vehicles, a business **must enrol
  and become an approved maintenance provider within that network.**
- The enrolment package comprises a **Managed Maintenance Supplier Agreement, a
  business profile, and a W-9**.
- **The vendor enrolment guide is dated 2026-07-01.**
- Separately, registration on the **Georgia Procurement Registry is free** and
  **usually approved within 1–5 business days**, requiring business details,
  NIGP commodity codes and contact information.
- **NIGP code 92847** covers general vehicle maintenance and repair, including
  oil changes.

Sources:
[DOAS vendor enrolment guide](https://doas.ga.gov/sites/default/files/2026-07/Vendor%20Enrollment%20Guide.pdf)
·
[Georgia Procurement Registry](https://ssl.doas.state.ga.us/gpr/eventDetails?eSourceNumber=40300-DAS0000146&sourceSystemType=ps)
·
[Georgia fleet manual](https://www.doas.ga.gov/sites/default/files/assets/Fleet%20Management/Fleet%20Management%20Rules%20Policies%20and%20Compliance/Fleet%20Manual%20FY21%20Update%20v15%20-%20JS.pdf)

**Assumed by Torque:**

- **That DD84 could qualify at all is an assumption and a weak one.** DD84 is an
  ECU and EFI calibration and diagnostics business. **Fleet maintenance is oil
  changes and repairs.** No diagnostics-specific NIGP code was found.
- No enrolment fee was found. **Absent, not zero** — scored neutral-up.
- Volume, rates and contract value are entirely unknown.

**What this resolves, and why it is the result:**

**The 2026-11-30 scan scored a fleet-maintenance vendor opportunity at
`Source reliability` 4/15, recording that "a Georgia state vendor document
conflates Holman with Element Fleet Management, a different company" and that
"no enrolment page found at all".** It scored `Accessibility` 10/20 as
"completely unestablished".

**Today a Georgia state document dated 2026-07-01 names the partner, names the
enrolment requirement, and names the three documents it takes.** **The
twenty-one-day-old conflict is resolved in favour of Element Fleet Management,
and an enrolment route now exists on the record.**

**Component breakdown:**

| Component           | Score      | Reasoning                                                                                                                                                                                      |
| ------------------- | ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Financial value     | **12/25**  | Recurring state work would dwarf $3,507.86 of all-time revenue — **but the industry fit is unestablished and may be wrong.** Volume unknown                                                    |
| Accessibility       | **13/20**  | **Up from 11-30's 10/20 neutral**: a route, a document package and a free 1–5 day registry step now exist. Held below 15 because qualification is unresolved                                   |
| Time sensitivity    | **3/15**   | Rolling enrolment, no deadline — **3 by the rule, not 0**                                                                                                                                      |
| Source reliability  | **10/15**  | A state agency's own enrolment guide, dated six months ago, **resolving a conflict trade press created. Not 15: the PDF could not be fetched** and reaches this brief through a search summary |
| Capital requirement | **7/10**   | Registry registration **free (established)**; enrolment fee **unknown, scored neutral-up**                                                                                                     |
| Complexity          | **5/10**   | Three documents plus code selection; **no diagnostics code found — neutral, because unknown is not zero**                                                                                      |
| Risk                | **4/5**    | An enrolment commits nothing, **but an approved supplier accepts performance standards**                                                                                                       |
| **Total**           | **54/100** | **Limited or Specialized**                                                                                                                                                                     |

**54 is one point below the 55 threshold that would require a due-diligence
task.** **No component was adjusted to cross it.** The temptation to move
`Financial value` from 12 to 13 was real and refused: the fit question is the
weakest part of this candidate and inflating the axis that measures it would be
the dishonest move. **Recorded as T-399 in verification rather than as a
due-diligence task**, which is what the threshold actually permits.

**Next action (not taken):** confirm whether an ECU-calibration business is
eligible as a maintenance provider at all, **before** spending effort on a
registry entry. **Owner decision required to contact anybody.**

---

### 2. JDA Turntable Revolving Loan Fund — duplicate, merged into T-191

**Already tracked. The 2026-12-14 scan scored it 50/100.** Not re-scored as new;
**the earlier record is not destroyed.**

**What today's search adds — and all of it is unfavourable:**

| New detail                                       | Effect on the score                                                                                                 |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------- |
| **$250 non-refundable application fee**          | Lowers capital requirement                                                                                          |
| **Three years of business tax returns required** | Lowers accessibility                                                                                                |
| **Minimum credit score 650**                     | Lowers accessibility                                                                                                |
| **The county's notice is dated March 2024**      | Lowers source reliability — **the terms may not be current and cannot be checked, because `accgov.com` is blocked** |

Stated terms: **2% APR, 30-month term, $3,001–$25,000**, for businesses in
Athens-Clarke County and the City of Winterville. Source:
[ACC notice](https://www.accgov.com/CivicSend/ViewMessage/message/224805) ·
[Turntable programme page](https://investathensga.com/entrepreneurship-and-small-business/grow-2/turntable/)

**Three years of tax returns is the binding constraint, not the county
question.** T-164 gates eligibility; **the returns requirement may gate it
regardless**, and this record does not hold whether DD84 has three years of
them. **Not asserted either way.**

**Whether the owner's credit score meets 650 is not established and was not
inferred** — a credit-monitoring alert on 2026-12-19 reported a score
improvement, **which is not a score.**

---

### 3. Athens-Clarke County Revolving Loan Fund — duplicate

**Already tracked.** Stated by source: loan amounts depend on need and run **up
to $150,000**; the fund **may only provide up to 40% of the financing package**;
**all loans must be secured**; the business must be **licensed in and located in
Athens-Clarke County**. Source:
[ACC RLF guidelines](https://www.accgov.com/DocumentCenter/View/44614/ACC-RLF-Guidelines)
· [RLF FAQ](https://www.accgov.com/DocumentCenter/Home/View/44613)

**Assumed by Torque — and flagged as the interesting part:** the 40% cap means
the fund is **designed to stack rather than to fund alone.** Against an SBA 504
structure of roughly 50% bank / 40% CDC / 10% borrower, **an RLF participation
could in principle cover part of that stack.** **That is a structural
observation, not advice, and nobody has confirmed the two programmes combine.**

---

## 4. The SBA 504 programme — not scored, and the reason is the finding

**Searched and deliberately not scored.** It is a financing mechanism DD84 is
already pursuing, not a dated opportunity, and **the search returned conflicting
thresholds from sources that cannot be reconciled from here:**

| Term                     | Conflict                                                                                                                                                                             |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Tangible net worth limit | **$20 million** (newer sources) vs **$15 million** (a certified development company's own page — **not cited by URL: it is a lender, and T-256 says stop adding institution names**) |
| Net profit limit         | **$6.5 million** vs **$5 million**                                                                                                                                                   |
| Owner-occupancy          | **Consistent: 51% of an existing building, 60% for new construction**                                                                                                                |
| Minimum borrower equity  | **Consistent: 10%**, higher for newer businesses or single-purpose property                                                                                                          |
| Maximum loan             | $5.5 million                                                                                                                                                                         |

Source: [SBA 504 programme](https://www.sba.gov/loans/504-loans/) ·
[GA504](https://www.ga504.com/sba-504-loan)

**Neither of the conflicting figures is anywhere near binding on DD84**, whose
all-time revenue is $3,507.86 — **so the conflict is noted and not resolved,
because resolving it would change nothing.** Two further 2026 policy claims
appeared in a single source only and are **not repeated here as fact.**

**The occupancy rule is the one that matters to DD84** and it is consistent
across sources: **51% of an existing building.**

---

## 5. Not found this run

- **No Georgia state small-business grant with a confirmed December 2026
  deadline.** The December dates that surfaced belong to national or
  non-business programmes.
- **No FY27 Athens-Clarke County CDBG economic-development award announcements**
  — the dashboard covers 2025-07-01 to 2026-06-30 only.
- **No current open Georgia state solicitation for diagnostics specifically.**

**Each of these is a negative result from a search that ran, not a section that
was skipped.**

---

## 6. Register

**Two tasks added: T-399, T-400. Neither is a due-diligence task**, because
nothing scored 55 or above.

| Task  | What                                                                                                                 |
| ----- | -------------------------------------------------------------------------------------------------------------------- |
| T-399 | The 11-30 Element/Holman conflict is resolved; enrolment route exists; scored 54, one below threshold                |
| T-400 | Primary-source validation blocked — three official hosts refused, including the one carrying the top local candidate |

**T-191 and T-164 were not modified.** Today's findings make T-191 harder rather
than easier and **the register already says it is gated.**

---

## 7. Top three, deadlines, and the owner decision

| Rank  | Opportunity                                    | Deadline                                | Needs                                                                   |
| ----- | ---------------------------------------------- | --------------------------------------- | ----------------------------------------------------------------------- |
| **1** | **Georgia fleet maintenance vendor enrolment** | **None — rolling**                      | Confirmation that an ECU-calibration business qualifies at all          |
| **2** | JDA Turntable Revolving Loan Fund (T-191)      | **None stated; terms dated March 2024** | **T-164**, three years of tax returns, a 650 score, $250 non-refundable |
| **3** | ACC Revolving Loan Fund                        | **None stated**                         | **T-164**, security, and a financing package it can be 40% of           |

**No deadline falls before the next scan.** **That is a real result and not an
empty one** — three candidates, none time-critical, and the reason none can move
is a single unanswered question.

### The decision the owner needs before the next scan

**Answer T-164: where is DD84 located, and is it licensed in Athens-Clarke
County?** It is Critical, it has been Awaiting Owner for weeks, **and it gates
every local opportunity this routine has found in five consecutive scans.**
**One answer unlocks the scanning, or ends it honestly.**

**Behind it: A-27.** Three official hosts were refused this run, including the
county's. **Until that is decided, no deadline in any future scan can be
validated at its source, and every one of them will carry the same caveat as
this one.**
