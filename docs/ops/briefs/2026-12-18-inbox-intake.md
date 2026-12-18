# DD84 inbox and lead intake — 2026-12-18

Routine fired 10:20:35Z. Run started 10:20:47Z, **read from the clock** (T-116).

Checkout verified: `HEAD` = `origin/claude/claude-md-docs-cqvhy6` = `9a979da`,
clean, no `src/`. **149 tracked files against the prompt's 28** — ninety-seventh
consecutive run.

Class A, drafting only. **Nothing sent, forwarded or replied to. No label
applied, no mail state changed, no attachment downloaded, no link followed.**

---

## 1. DD84 ran a live remote-tuning job yesterday, and it is nowhere in this record

**This is the first time this record has caught a tuning job while it was still
running.** Between 17:23Z and 22:09Z on 2026-12-17, a complete
remote-calibration revision cycle took place in the business mailbox.

| Time (UTC) | Direction | What moved                                                                                        | State      |
| ---------- | --------- | ------------------------------------------------------------------------------------------------- | ---------- |
| 17:23Z     | **in**    | A calibration file and a datalog                                                                  | Read       |
| 17:25Z     | **out**   | "I received the tune file and data log. Give me about 30 minutes to an hour to review"            | Sent       |
| 19:50Z     | **out**   | A revised calibration **plus a DD84 scanner channel configuration**, with a request for a datalog | Sent       |
| 20:30Z     | **in**    | First datalog back (≈4.4 MB)                                                                      | Read       |
| 21:39Z     | out       | A message with **no body at all** — quoted text only                                              | Sent       |
| 21:40Z     | **out**   | **Revision #2**, with a request for another datalog                                               | Sent       |
| 22:09Z     | **in**    | **Second datalog back (≈2.7 MB)**                                                                 | **UNREAD** |

Thread `1a28507b0e83da35` holds the exchange; the two datalogs arrived as
separate threads, `1a285b2d81c6cf01` and `1a2860dd810453b0`, because **Gmail
threads by subject and both carried none** (T-341).

**Vehicle: a 6.2 litre running a stage-4 camshaft package.** Read from file
naming, not from any written scope — **no message in this exchange contains a
scope, an instruction, a price or a caveat.** Counterparty identity, addresses
and file names are withheld.

### What is owed, and by whom

**The customer is not the one holding this up.** DD84 asked for a datalog at
21:40Z and **it arrived 29 minutes later, at 22:09Z. It has now been unread for
12 hours and 14 minutes.** The revision cycle is stalled on DD84's side, not the
customer's.

**Two calibrations were delivered in one evening and the operating record holds
no task, no price, no scope and no invoice for any of it.** T-381, T-382.

### This is the second one in five days

The 2026-12-13 delivery (**T-350**, Critical, past due since 12-14) went to a
**different recipient on a different mail domain**, confirmed this run by one
`in:sent` read of the 12–14 December window, which returned exactly one thread.

**So DD84 has delivered calibration work to two different customers inside five
days, and priced neither.** T-350 recorded the first as an anomaly. **Two is not
an anomaly, and this record should stop treating it as one.** T-383.

**Against $0.00 of invoiced receivables and $1,049 of priced work never
invoiced** (T-185, T-221), this is the same failure a third and fourth time:
**the work is being done; the invoicing is not.**

---

## 2. An advertising account this record has never mentioned, with a cap that expires

**OpenAI Ads Platform wrote to the business address as an advertiser.** Read in
full from thread `1a2859dc3ca7b933`, 2026-12-17T20:06:34Z.

Verbatim: _"we're retiring Max Bid for conversion campaigns and Max CPC for
click campaigns the week of January 4, 2027"_, and _"we'll automatically switch
any active ad groups still using Max Bid to Target CPA... By default, we'll use
your current maximum bid as your new target."_

**And then, in the platform's own words: "These targets are averages, not caps
on individual bids."**

**That is a cap becoming a not-cap.** A maximum bid is a ceiling. A target CPA
is an average the platform works toward over time, which it says explicitly does
not cap any individual bid.

**What is established:** a ChatGPT Ads account exists for this business, the
platform addressed it directly, and `grep -rin 'openai ads'` across `docs/`
returns nothing — **this record has never once mentioned it.**

**What is not established, and this run cannot establish it:** whether any
campaign is active, whether any ad group uses Max Bid, and what any bid is set
to. **The email is conditional — "If you use either" — and reading the account
means signing in to Ads Manager, which is a live system and outside Class A.**
Reported as an exposure to check, not as a charge that will happen. T-384.

---

## 3. Money with dates on it

**Amounts withheld under A-19 where one existed. Where none existed, this says
so rather than implying one was hidden.**

| Date           | Event                                                                                           | Amount                                                                                                                                        | Thread             |
| -------------- | ----------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ |
| **2026-12-21** | **A card issuer's AutoPay, set to the full statement balance**, withdrawn from the bank account | **None stated in the message** — the figure is the statement balance, which lives in the account, not the email                               | `1a284b6c538c6a35` |
| **2027-01-04** | A-39's monthly fulfilment subscription, next charge                                             | Withheld, A-19                                                                                                                                | per A-39           |
| **2027-01-04** | The advertising bid change above                                                                | Not a charge — a control change                                                                                                               | `1a2859dc3ca7b933` |
| 2027-01-01     | A supplier's marketing says LS/LT prices rise                                                   | Not read in full — this is the subject line and preheader of a promotional email, **a vendor's marketing claim, not a supplier price notice** | `1a284a1329e6188a` |

**Two automatic financial events now land on 2027-01-04**, and the AutoPay is
set to statement balance — **the full balance, not a minimum.** T-386, T-388.

### The bank has contradicted an assumption in A-39

Thread `1a2871deca1deb2d`, 2026-12-18T03:06:54Z: the business debit card
**"remains off, as you requested in online or mobile banking"** on
**2026-12-14**. Consistent with the 12-15 intake, which recorded it going off at
2026-12-14T20:27:34Z. **It has now been off for four days by the bank's own
account.** Card tail withheld.

**And the same notice says this, verbatim: "Recurring payments as well as
credits, refunds and reversals may be approved, even while your card is off"**,
and **"Turning your card off will not stop card transactions presented as
recurring transactions."**

**So turning the card off does not stop A-39's subscription.** If the decision
on A-39 rested on the card being off, **the bank's own notice says that is not a
control.** A-39 asks whether to keep a monthly subscription that has produced
one lifetime order; **this does not answer it, but it removes one answer.**
T-385.

---

## 4. Someone is impersonating Shopify

**A sender displaying as "Shopify Partners", signing "Shopify Partners Team",
writing from a `gmail.com` address.** Thread `1a284706de150415`, read in full.
"Your store has been identified as a potential candidate for consideration in
our Q4 Partners Growth Program... simply reply to this email."

**Shopify does not send partner-programme mail from gmail.com.** The display
name, the sign-off and the reply-to-engage hook are a brand-impersonation
pattern. **Not claimed: that it carries malware or a credential trap** — there
is no link and no attachment in it, only a request to reply. **What is claimed:
the sender is not Shopify and presents as Shopify.** T-387.

**It is the second party working this angle on this mailbox.** A separate
correspondence — thread `19c04c2c034de2f0`, now **fourteen messages**, last
message 2026-12-18T01:36Z — opens _"As a Shopify Partner, the more store owners
I help succeed, the more Shopify recognizes and rewards my work."_ **The
2026-11-11 intake recorded that approach as "not a lead and is not recorded as
one." It has since grown to fourteen messages and the owner has been replying.**
The earlier judgement is not being reversed here — **it is being reported that
the thread outgrew it.**

---

## 5. Leads

**New customer enquiries this run: zero.**

The spec's capture fields are not filled for the live tuning job above **because
the job is not an enquiry — it is work in progress**, and because **not one of
the eleven fields is stated anywhere in the exchange**: no name in the body, no
vehicle statement, no requested service, no urgency, no source and no price. The
job exists as attachments and two sentences of courtesy. **Inventing the fields
from file names is exactly what this routine must not do.**

Two cold approaches arrived (an unsolicited "2027 AI sales opportunities" one-
liner from a free mail account, and the impersonation above). **Neither is a
lead and neither is recorded as one.**

---

## 6. What the mailbox looks like

Exact figures from `list_labels` `threadsTotal` (T-319), never an estimate:

| Label      | Threads | Unread |
| ---------- | ------- | ------ |
| Respond    | **35**  | **28** |
| Pitch      | 90      | 77     |
| Marketing  | 1,627   | 1,535  |
| Inbox      | 25,702  | 23,233 |
| **Drafts** | **54**  | —      |

**Respond has held at 35 and 28 for sixteen consecutive days.**

**And the draft count has not moved either — still 54.** That matters more than
it looks: **the owner sent four messages yesterday and used none of the 54
drafts.** This routine has been preparing drafts for weeks and **the one day the
owner was actively corresponding, the queue went untouched.** Not a
recommendation — an observation about whether the drafting is reaching anyone.
Raised under T-332, not as a new task.

---

## 7. Drafts prepared this run — NONE

**No draft was prepared.** The one exchange that warrants a reply — the unread
datalog — **needs a calibration decision, not a courtesy note**, and reviewing a
datalog is the owner's technical work, not something this routine can draft
around. **A "received, will review" message would restart the clock without
moving the job**, and the owner already sent that sentence at 17:25Z yesterday.

**Nothing in this run was sent, and nothing was queued to send.**

---

## 8. Not available this run

| System                          | State                                             |
| ------------------------------- | ------------------------------------------------- |
| Stripe                          | No MCP server                                     |
| PayPal                          | Sign-in refused since 12-11; authorisation needed |
| Shopify Balance                 | Token lacks `read_shopify_payments` (T-346)       |
| Bank / card issuer              | No connector — read only through alert mail       |
| `accgov.com` and external pages | WebFetch dead at DNS; A-27 pending (T-98, T-361)  |

**No total in this brief spans a system that could not be read.**

---

## 9. Register

**Eight tasks added: T-381–T-388.** Nothing closed.

| Task      | Priority     | What                                                                              |
| --------- | ------------ | --------------------------------------------------------------------------------- |
| **T-381** | **Critical** | Yesterday's revision cycle is absent from this record                             |
| **T-382** | **Critical** | The requested datalog has been unread 12 hours; the job is stalled on DD84's side |
| **T-383** | **Critical** | Two customers, five days, neither priced nor invoiced                             |
| T-384     | **High**     | A ChatGPT Ads account exists; its bid cap becomes an average from 2027-01-04      |
| T-385     | **High**     | The card being off does not stop recurring charges — bears on A-39                |
| T-386     | **High**     | AutoPay takes the full statement balance on 2026-12-21                            |
| T-387     | Normal       | A sender presenting as Shopify from a free mail account                           |
| T-388     | Normal       | A supplier's marketing claims an LS/LT price rise on 2027-01-01                   |

---

## 10. What the owner needs today

**1. Read the datalog that arrived at 22:09Z last night and finish the job
(T-382).** A paying customer did what was asked within half an hour and has been
waiting twelve hours. **This is the only item here with a customer on the other
end of it.**

**2. Price the two delivered jobs (T-383, T-350).** Two customers have received
calibration work in five days. **A-21 still gates the price**, and these two
rows take it to **nineteen rows gated — the largest block on the board**,
counted from the approval column this run rather than carried forward.

**3. A-40 publishes the customer-facing agent in 3 days 5 hours**, at
2026-12-21T16:07Z. Unchanged from yesterday and still undecided. **Inaction
publishes it.** The same day carries the AutoPay withdrawal.

**Nothing in this brief needs approval to send, because nothing was drafted.**
What it needs is the owner's hands on a datalog and a price.
