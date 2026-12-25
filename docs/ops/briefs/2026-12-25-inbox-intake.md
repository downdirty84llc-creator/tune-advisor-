# DD84 inbox and lead intake — 2026-12-25

Routine fired 10:20:44Z. Run started 10:21:01Z, **read from the clock** (T-116).

Checkout verified: `HEAD` = `origin/claude/claude-md-docs-cqvhy6` = `697aaf4`,
clean, no `src/`. **161 tracked files against the prompt's 28** — one hundred
and sixth consecutive run.

Window: **since the 2026-12-24 intake (OL-0173).**

Class A, drafting only. **Nothing sent, forwarded or replied to. No label
applied, no mail state changed, no attachment downloaded, no link followed.**

**This run corrects two things this record got wrong, and both corrections came
from reading sent mail it had not read.**

---

## 1. Correction: the refusal reason was in the mailbox the whole time

**On 12-23 and again on 12-24 this record stated that the marketplace refusal
reason "is not stated anywhere" and "sits behind a console link this routine
does not follow." That was wrong.**

**It is in the owner's own outbound message of 2026-12-21T12:34:40Z**, thread
`1a29898cf1ef3efa`, quoting what the seller console says:

> _"Seller Center still says TikTok could not verify the authenticity of the
> primary representative's proof of address after resubmission. **We received
> the same notice on November 30** at the seller email address I am writing
> from."_

**So the reason is: the primary representative's proof of address could not be
verified as authentic.**

**How the error happened, plainly: this record searched the inbound refusal for
a reason and never looked in sent mail.** The owner had already read the console
and written down what it said. **Two consecutive briefs reported an unknown that
was sitting in the same mailbox, one folder across.**

**Two further things that message establishes:**

- **The same notice arrived on 2026-11-30**, so this is **nearly a month old**,
  and the 12-22 and 12-24 notices are the third and fourth in a sequence — **not
  the first two, as T-413 and T-416 imply.**
- **A resubmission did occur** ("after resubmission"). **T-416 offered two
  possibilities — resubmission refused again, or the same notice re-sent — and
  one of them is now established**, though which of those produced the 12-24
  notice specifically still is not.

T-413 retitled to carry the reason.

---

## 2. Correction: the undelivered message was not "an older ticket"

**On 12-23 this record said the undelivered chase "concerned an older ticket"
and explicitly declined to connect it to the refusal. It is the same matter.**

**There were two messages on 12-21, and this record conflated them:**

| Time          | Subject                                                                          | Delivered?                  |
| ------------- | -------------------------------------------------------------------------------- | --------------------------- |
| 11:49:24Z     | A support-ticket follow-up                                                       | **Yes**                     |
| **12:34:40Z** | **"DD84 US seller application – request for manual review of proof of address"** | **No — permanently failed** |

**The second is a formal request for manual review of the refused application.**
It asks for a verification specialist to identify the specific blocking issue,
for confirmation of whether the latest submission was recorded as a correction
or an appeal, for where to submit an appeal if one is required, and for a case
number.

**It is the appeal, and it never arrived.**

---

## 3. The appeal failed permanently — and that address does not accept mail at all

**Delivery failed for good at 2026-12-24T15:15:48Z** after three days of
retries.

| Notice                   | Status                                |
| ------------------------ | ------------------------------------- |
| 2026-12-21T16:46:46Z     | Delay — 67 hours of retries left      |
| 2026-12-23T06:01:41Z     | Delay — 30 hours left                 |
| **2026-12-24T15:15:48Z** | **Failure — "Message not delivered"** |

**The cause is precise and it is not a rejected message.** Every attempt reports
`Status: 4.4.1` and **"The recipient server did not accept our requests to
connect"**, with **nine connection timeouts per notice across three different
address ranges on three different days.**

**So the seller-support address does not accept mail.** **The refusal notices
come from an address that cannot be written to** — and **DD84's appeal has been
sitting undelivered since 12-21 while two more refusals arrived.**

**T-414 is closed Done: the question "did it deliver?" is settled — it did
not.** **The live consequence is new**: the appeal needs a route that works, and
the console's own appeal and manual-review forms are the routes the refusal
notices name. **Reaching them means a live system outside Class A.** T-420.

---

## 4. Google has been answering T-369 all along, from the customer's side

**T-369 asked what DD84's trading hours are and this record could never find
them. The Google Business Profile has been publishing them.**

**Read in full**, thread `1a2a798135801931`, 2026-12-24T10:28:11Z. It shows
**what customers currently see**:

| Holiday                        | Date              | **Published to customers now** |
| ------------------------------ | ----------------- | ------------------------------ |
| **New Year's Day**             | Friday 1 January  | **9:00 AM – 5:30 PM**          |
| **Martin Luther King Jr. Day** | Monday 18 January | **9:00 AM – 5:30 PM**          |

**So DD84's listed hours are 9:00 AM – 5:30 PM**, and that is a verified
operating fact this record did not hold until today.

**Google is prompting for special hours to override them**: _"When your business
has an irregular schedule, like holidays or special events, you can enter
special hours in advance to let customers know when you're open."_ And: **"We
may call you to make sure they're accurate. We'll never ask for payments over
the phone."**

**The structural point, which is bigger than the two dates:** **the listing
publishes hours whether or not anybody maintains them.** T-369's gap was never
that DD84 has no published hours — **it is that nobody has confirmed the
published ones are true.** **A customer looking DD84 up today is being told
something.**

**Not asserted: what the listing showed for Christmas Eve or Christmas Day.**
This notice concerns January. T-421.

### A second profile exists

The notice offers to _"update holiday hours for your 1 other business."_ **So
the account carries a second Business Profile.** **Recorded as a fact and not
identified** — this record does not know which business it is, and will not
guess.

---

## 5. A fifth decline — and a second card declined in the same minute

| Time                     | Card                                                               | Merchant           | Amount             |
| ------------------------ | ------------------------------------------------------------------ | ------------------ | ------------------ |
| **2026-12-24T11:32:10Z** | **A card issuer's card** — "You locked your card: It was declined" | A mobile app store | **Withheld, A-19** |
| **2026-12-24T11:32:17Z** | **The business debit card** — off                                  | The same merchant  | **Withheld, A-19** |

**Seven seconds apart, the same purchase, two different cards, both refused
because both are locked or off.**

**This is the fifth decline on the business card in twenty days and the first
time the record has seen a second card fail on the same attempt.** T-385 said
the card being off is not a spending control; **T-405 showed a purchase
completing anyway on another rail. Today shows two rails closed at once.**
T-422.

### A correction to how this record has described the card

**The reminder of 2026-12-25T03:05:56Z says the business card has been off "as
you requested in online or mobile banking"** on **2026-12-21** — the quotation
ends before the date, which the notice gives in US format.

**This record has been saying "off since 2026-12-14."** **The bank now dates it
to 12-21** — consistent with the on/off toggle the 12-21 intake recorded at
09:45Z and 09:49Z. **So it was turned back on at some point and off again; it
has not been continuously off for eleven days.** Corrected here.

---

## 6. Reported, not taken up

**The other business's own product sent a weekly digest** to this mailbox —
"Georgia weekly source digest, 2026-12-17 to 2026-12-23", reporting **four
currently published opportunities verified within the last 30 days.**

**That is the Georgia Opportunity Ledger operating.** `CLAUDE.md` is explicit
that the two businesses are separate. **Recorded as having arrived; not taken up
as DD84 work, and nothing in it becomes a DD84 or a Ledger record here.**

**Personal and not tasked:** a consumer card toggled on and off 49 seconds apart
on 12-24, a brokerage trade confirmation, a bank statement (**figure withheld,
A-19**), and family-device notices.

---

## 7. Leads

**New customer enquiries this run: zero.** **It is Christmas Day.**

No cold pitch, no vendor approach, no customer message arrived in the window.
The only business-relevant mail was automated.

---

## 8. Still open

| Item                                          | State                                               |
| --------------------------------------------- | --------------------------------------------------- |
| **The dealer application**                    | **Unread — 3 days 9 hours** (received 12-22T00:48Z) |
| **A-37, the front door**                      | **Ends 2026-12-28 — three days**                    |
| The transmission offer with no quotable price | T-411                                               |
| The agent, live, conversations unobservable   | Day 4                                               |
| Six calibrations, unpriced                    | T-393, T-412                                        |

**Nothing has been sent since 2026-12-22T14:01:54Z.**

---

## 9. Register

**T-414 closed Done.** **Four tasks added: T-420–T-423.** **T-413 retitled to
carry the refusal reason.**

| Task      | Priority | What                                                                                            |
| --------- | -------- | ----------------------------------------------------------------------------------------------- |
| **T-420** | **High** | The appeal never delivered and that address refuses all mail; another route is needed           |
| **T-421** | **High** | The Business Profile publishes 9:00–5:30 and asks about New Year's Day; nobody has confirmed it |
| T-422     | **High** | Fifth business-card decline, and a second card declined in the same minute                      |
| T-423     | Normal   | A second Business Profile exists on the account; not identified                                 |

---

## 10. What the owner needs today

**It is Christmas Day and nothing here needs doing today.** The three items
below are stated because the brief is required to name them, **not because any
of them should interrupt the holiday.**

**1. A-37 — the front door ends 2026-12-28**, which is Monday. **Yesterday's
brief established there is no working day between now and then.**

**2. The New Year's Day hours (T-421).** Google is asking, the listing currently
says 9:00 AM – 5:30 PM, **and the only person who knows whether that is right is
the owner.** New Year's Day is a week away.

**3. The dealer application (T-402)**, unread three days nine hours.

**No draft awaits approval to send, because none was prepared.** **The one thing
this run would have drafted — the appeal — the owner already wrote on 12-21, and
it could not be delivered.**
