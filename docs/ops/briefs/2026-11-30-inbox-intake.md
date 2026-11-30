# DD84 inbox intake — 2026-11-30

Run 10:20:41Z–10:26:10Z (both read from the clock, T-116). Window:
`newer_than:3d` (since 2026-11-27 10:21Z — the weekend). Accounts scanned:
Gmail, the business account. Not reached: Superhuman Mail, Stripe (no MCP server
exists), PayPal, Canva.

Threads reviewed: **56** distinct. **Actionable: 9. Mapped to existing rows and
verified unchanged: 7. No-action: 40.** **New leads: 0. New drafts: 0.** Drafts
enumerated: **52**.

Arithmetic: the window sweep returned 50; the three-day personal and important
queries added 2 the sweep did not reach; **4 tracked threads were opened one at
a time to verify read state**. **50 + 2 + 4 = 56**, and **9 + 7 + 40 = 56**.

**Skeleton committed at `aa774b1`** before the write-up.

---

## 0. The six queries

`HEAD` equalled origin at **`dcd39c2`**, no `src/`, clean, **116 tracked files
against the prompt's 28 — sixty-fifth run reporting the drift** (A-10).

| #     | Query                                         | Returned                                     |
| ----- | --------------------------------------------- | -------------------------------------------- |
| 1     | `category:primary newer_than:3d`              | **0 — blind, sixth consecutive run** (T-238) |
| 2     | `is:important newer_than:3d`                  | 7                                            |
| 3     | `in:sent newer_than:3d`                       | **0 — nothing sent in three days**           |
| 4     | `[Superhuman]/AI/Respond` + `/Waiting`        | Pre-existing backlog, **none new**           |
| 5     | `list_drafts`                                 | **52**, paginated to exhaustion (50 + 2)     |
| 6     | `newer_than:3d -in:sent -category:promotions` | **50**                                       |
| diag. | `category:personal newer_than:3d`             | 11                                           |

---

## 1. Urgent — a developer account six days from closure, warning unread

**Thread `1a116c8c96396572` holds the whole ladder, and reading all three
messages is what makes it a finding rather than a reminder:**

| Sent                     | Says          | Read?      |
| ------------------------ | ------------- | ---------- |
| 2026-10-07T14:33:39Z     | **"60 days"** | Read       |
| 2026-11-06T00:33:32Z     | **"31 days"** | Read       |
| **2026-11-29T07:22:38Z** | **"7 days"**  | **UNREAD** |

**Deadline: fix before 2026-12-06 — six days from today.** The account is "at
risk of being closed because it's not being used".

**The remedy is not a five-minute fix, and that is the part the register did not
have.** The notice states two requirements: **verify the email address and phone
number on the account details page**, and **create and publish an app, or
publish an update to an existing app**.

**Publishing an app in six days is a project, not a task.** And **the
phone-verification half collides with a pending packet**: T-141 already records
that Google Play trader status publishes a phone number, which is what **A-17**
has been pending on. **So the cheap half of the remedy is blocked on an
unanswered packet and the other half is not cheap.**

**T-143 updated. T-262 raised for the collision**, because the register
currently shows the deadline without showing that one of its two remedies is
gated.

---

## 2. A second card has failed on the same subscription

**Thread `1a221917e3804380`, 2026-11-28T09:51:52Z, UNREAD.**

**The sequence, across three notices in four days:**

1. **2026-11-26** — a credit card went **over its limit**; the issuer approved
   the charge anyway (T-258). The charge was a **monthly software
   subscription**.
2. **2026-11-28** — for that same subscription, **the primary card could not be
   used, and a backup card was charged instead.**

**So two different cards have now failed to carry one recurring monthly software
charge, two days apart.** **T-103 records this exact pattern from October** —
the website front door renewing on a backup card after the primary refused. **It
is the second occurrence, on a different service and different cards.**

**Withheld:** both cards' last four digits (§5), the amount and the order number
(A-30 — and the amount is the same one the over-limit notice named, withheld
there too), and the subscription's vendor. **The shape is publishable and the
shape is the point: the business is now relying on fallback payment methods for
recurring software.** **T-263, Critical.**

---

## 3. A dated decision expires tomorrow, unopened

**T-248: the 8% building increase lands 2026-12-01 — tomorrow.** Thread
`1a210cb19bb24468` re-read directly today: **still `UNREAD`, five days on**, and
still filed under promotions.

**The message offered to lock the current price before the increase.** Nothing
in this record says the offer has been taken, declined or read. **Tomorrow it
stops being a decision and becomes a fact.**

---

## 4. Still unread, each verified by opening the thread

**Per T-254, read state was checked by direct read, never by absence from a
list.**

| Row       | Thread             | Unread since | Note                                              |
| --------- | ------------------ | ------------ | ------------------------------------------------- |
| **T-237** | `1a20a3a6463daace` | **day 7**    | The processor sign-in from an unrecognised device |
| **T-243** | `1a20e57c11cfe22e` | **day 6**    | The phishing attempt                              |
| **T-248** | `1a210cb19bb24468` | **day 5**    | **The 8% lock-in — expires tomorrow**             |
| **T-262** | `1a2262f3835aa521` | day 1        | **The "7 days" closure warning**                  |

---

## 5. A fourth unread credential or sign-in notice in eight days

**Thread `1a21cf55897f3474`, 2026-11-27T12:22:50Z, UNREAD.** A brokerage
**"confirming a recent username inquiry or a change to your username and/or
password"**, addressed to the account holder by full legal name.

**Set against the record, it is the fourth in eight days, each on a different
platform, and every one is unread:**

| Date           | Platform                | Event                                      | Row       |
| -------------- | ----------------------- | ------------------------------------------ | --------- |
| 2026-11-23     | A payment processor     | Sign-in from an unrecognised device        | T-237     |
| 2026-11-24     | Google account          | A new sign-in on Windows                   | T-247     |
| 2026-11-27     | A family Google account | Password change, recovery, a code          | T-260     |
| **2026-11-27** | **A brokerage**         | **Username or password change or inquiry** | **T-265** |

**No conclusion is drawn, and the innocent reading is entirely available**: a
person tidying up credentials across their accounts over a holiday weekend would
generate exactly this. **What is certain is that four credential events arrived
in eight days and nobody has opened any of them**, so the innocent reading is
assumed rather than established.

**Withheld:** the account holder's full legal name, the reset links, and the
notice's reference identifier. **Classified personal**, like the brokerage's
price alerts, **but reported** because a credentials event is not the same class
as a price alert. **T-265, Normal** — because the likeliest reading is routine.

---

## 6. Money

- **An automatic payment went out to an overseas software vendor** (thread
  `1a21cc5c473bbd3e`). **Amount withheld under A-30; the payee's name
  withheld.** **Read from mail, because that wallet's connector authorisation is
  expired** — which is why this is the first activity from it the record has
  seen in weeks. **T-266.**
- **Three more debit-card on/off pairs across the weekend** —
  `1a21f16239cf57eb`→`1a21f3367de82059`, `1a222aac8c593438`→`1a222ae60e7dc1a4`,
  `1a227e645ffd70cd`→`1a227e9f5bfbdbac`. **Per T-184 the pairs were looked for
  rather than halves reported; all three are complete.** T-104's programmatic
  pattern, now at three cycles in three days. T-205 updated, no new row.
- **A prepaid-card statement is ready** (`1a227957a8ffb50c`). **T-55 records
  that channel as absent from the venture registry**, so a statement now exists
  for an account the registry does not describe.
- **A credit-monitoring service reports a new high credit amount**
  (`1a228185c07957aa`) and **a consumer lender sent an update on a personal loan
  search** (`1a22330edbd8cad5`). **Both personal-adjacent and both withheld
  pending A-32**, which is exactly the question A-32 asks.
- **Nothing came in.** No order, no customer payment, no deposit.

---

## 7. A permissions request on the account this repository sits on

**Thread `1a21dfd332a9546c`, 2026-11-27T17:11:01Z, UNREAD.** **A GitHub App
installed on the account is requesting additional access.**

**Two things make this worth a row rather than a line.** The notice states that
**ignoring the request leaves the app's current permissions unchanged** — so
**the safe default requires no action and there is no urgency, only a
decision.** And the account in question is the one **this repository lives on,
which is public by A-13** — so an app's access to it is not a private matter.

**Withheld:** the installation identifier and the approval URL, which is a
single-click permissions action.

**Changing an integration's permissions is Class G and is not this routine's to
do.** **T-264.**

---

## 8. New leads

**None.** `category:primary` returned zero for the **sixth consecutive run**
(T-238), and the queries that do find humans returned no enquiry across three
days — the personal sweep is eleven threads, nine of them one marketplace's
marketing, one a family-account notice and one a vendor software notification.

---

## 9. Existing customers — a third consecutive run with no contact

**`in:sent` returned zero across the full three-day window.** The Ram thread was
re-read directly: **still 19 messages, still DRAFT 6 of 2026-11-25T01:08:23Z.**

**That is about 129 hours — five days and nine hours — with no message in either
direction**, after six revisions in four days.

**The holiday explanation has now run out.** It covered 11-26; it does not cover
a Friday, a weekend and a Monday morning. **Still no conclusion about why** — a
customer may simply be driving the car — **but the record should stop offering
the holiday as the reason.** **Six revisions of delivered work still carry no
price and no invoice.** A-21 row 1. T-255 updated.

| Row                           | State today                                       |
| ----------------------------- | ------------------------------------------------- |
| **T-223 / T-255** (Ram)       | **Silent ~129h at DRAFT 6. Unpriced, uninvoiced** |
| T-206 / T-224 (Silverado)     | Unchanged. Delivered, unpriced, uninvoiced        |
| T-249                         | Unchanged. No catalogue rung, no address          |
| T-64, T-37, T-66, T-177, T-95 | Unchanged                                         |

---

## 10. Two platform items that touch open rows

- **A marketplace sent an onboarding-document checklist** (`1a21f54503b26383`).
  **T-100 records that the same marketplace rejected DD84's proof of address as
  unverifiable.** So the platform is nudging for onboarding documents on an
  application its own verification already refused. **Noted against T-100; no
  new row** — it is the same blocker, not a new one.
- **A semiconductor and ECU-tooling vendor sent a software notification**
  (`1a21cd86b3fe75f3`). **Vendor name withheld** — bench and ECU tooling is
  excluded by §5. Noted; no action identified.

---

## 11. Conflicts found

**None new.** T-225's model-year conflict and T-249's catalogue gap are
unchanged. **Query 1 still matches nothing** (T-238), sixth run; the fix is
proposed and not applied because changing what an unattended routine does is the
owner's call.

---

## 12. Drafts prepared — NOT SENT

**No new draft was created, in this file or in the mail account.**

**Five items could attract a reply and none should get one from this routine:**

| Item                       | Why no draft                                                       |
| -------------------------- | ------------------------------------------------------------------ |
| The closure warning        | **No-reply address.** The remedy is work in a console, not a reply |
| The backup-payment receipt | **No-reply address**                                               |
| The brokerage notice       | **"Do not respond to this email"** — and it is personal            |
| The permissions request    | Answered in GitHub's settings, not by mail. **Class G**            |
| The building vendor        | **Replying to lock a price is a financial commitment, Class F**    |

**The backlog is 52**, paginated to exhaustion with an API-issued token. **The
newest draft is still 2026-11-21T16:52:10Z — nothing created or cleared in nine
days.** **A-31 remains unanswered.** T-228 stands.

The standing drafts for T-177 and T-95 remain **APPROVAL REQUIRED BEFORE SENDING
(Class C)** under A-29.

---

## 13. No action, with reason

- **Ten vehicle-listing digests, nine marketplace promotions, four freelance
  digests, two idea newsletters, a print-on-demand platform notice, an SEO-tool
  notice, a loyalty-points balance, a sports newsletter and a credit union's
  blog mailer** — marketing. No action.
- **Five family-device app-install notices and one family-account change
  notice** — personal, not business. Names and device names withheld. The
  credential-shaped one is at §5.
- **A cannabis retailer's promotional mail** — personal, not business.
- **A Ledger repository's encrypted production backup job failed**
  (`1a2267bce9342a49`, run on `main`). **Recorded as an observation and nothing
  more.** A failing _backup_ on a production system is serious, and the owner
  should know — **but the two businesses are separate by the owner's decision of
  2026-09-16, so the repository was not opened, no row was created, and nothing
  was written into `docs/growth/`.** **T-101 records "a third DD84 repository
  with failing CI, unknown to this register" and does not name it; whether that
  is this repository is not established and the two are not merged.**

---

## 14. Proposed labels (not applied)

Labels remain Class B with no approved taxonomy. **Nothing was applied, moved,
archived or marked read.**

- **`DD84/Deadline`** → the closure warning (12-06) and the building increase
  (12-01). **New and the one to act on**: both are dated, both are unread, and
  one expires tomorrow.
- **`DD84/Security`** → now six unread items across five platforms. **Fifth run
  proposing it.**
- **`DD84/Money/Fallback`** → the over-limit notice and the backup-payment
  receipt, which only mean something read together.
- `DD84/Personal` → the family and brokerage notices.

---

## 15. Not checked this run

- **Stripe** — no MCP server exists. The sign-in notice is read from mail
  headers only.
- **PayPal, Superhuman Mail, Canva** — authorisation expired. **The automatic
  payment at §6 was read from mail, not from the account**, so neither the
  amount nor the balance behind it can be confirmed.
- **The bank, the card issuer, the prepaid-card provider, Square, Melio, Capital
  on Tap** — no connector.
- **Shopify and Calendar** — not read this run; today's daily brief should read
  both live.
- **The developer console** — not reached. **Whether the email and phone are
  already verified cannot be checked from here**, so the remedy's two halves are
  reported as the notice states them, not as confirmed outstanding.
- **The GitHub App's requested scopes** — **not read.** The notice does not list
  them and the settings page was not opened; **the request is reported as
  existing, not as characterised.**
- **The Ledger repository** — **deliberately not opened.** §13.
- **Attachments** — none downloaded, opened or described.
- **Links** — **none followed**, including the payment-update link, the
  permissions-approval URL and the brokerage's reset links.
- **Mail state** — nothing read, starred, labelled or marked. **Every unread
  item in §1 through §7 was left unread.**
