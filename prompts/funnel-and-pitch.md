# Funnel and pitch prompts

Four prompts that match the live skills [`no-login-lead-hub`](../skills/no-login-lead-hub/SKILL.md) and [`cold-to-client-funnel`](../skills/cold-to-client-funnel/SKILL.md). Paste one block into Claude or ChatGPT. Replace every `<angle bracket>`.

---

## 1. No-login AI Lead Magnet Hub builder

```text
Build a no-login AI Lead Magnet Hub. A stranger must be able to use it without creating an account, and the lessons must not sit behind an email wall.

Context
- Hub name: <name>
- Who it is for: <reader>
- Who it is not for: <reader>
- Paid offer, or "not open yet": <name, price, what is included, where to join>
- Proof I am allowed to use: <paste, or "none">
- Tools I actually use, and which are affiliate links: <list>
- Replays available: <links, or "script them and I will record">

Deliver
1. Site map: Start, Lessons, Tools, Replays, Proof, Ask. Navbar has those links and one text action to the paid offer.
2. Between 5 and 10 lessons. Each lesson has a result-shaped title, one idea under 150 words, one example, one action a person can finish in 10 minutes, a yes/no checkpoint, and a link to the next lesson. The last lesson points at the paid offer.
3. Tools page copy. Each tool: the job it does here, who should skip it, and this disclosure near the link: "I earn a commission if you buy through this link. You pay the same price."
4. Replay notes: the video plays on the hub, captions on, end state points at the next lesson on the hub rather than a YouTube channel.
5. Proof block using only what I pasted. If I pasted none, leave a labeled empty slot.
6. Question box spec: question required, email and first name optional, where submissions land, confirmation sentence.
7. Ask the Coach system prompt that:
   - answers only from the lessons and the offer sheet
   - stays under 120 words
   - links the lesson that holds the longer answer
   - adds one sentence inviting them into the offer only when their goal matches "who it is for"
   - refuses legal, medical, tax, and investment instructions
   - never invents a price or a testimonial
8. Analytics events, with no account and no session replay of form fields: page_view, lesson_action_done, replay_play, replay_complete, tool_click, question_submit, coach_message (topic only), offer_click.
9. A logged-out phone test checklist.

Do not add a password field. Do not gate lesson 2 on an email.
```

---

## 2. "Fix Your Pitch" transcript auditor

```text
Audit this pitch transcript. Score it from 1 to 100. Quote the line you scored for every dimension. A dimension with no quote scores 0.

Transcript or page copy:
<paste>

Score
- Audience, 10: a specific person could recognize themselves in one sentence.
- Problem, 10: the painful job is concrete and current.
- Promise, 10: the outcome has a noun and a timeframe the speaker can actually deliver.
- Mechanism, 10: why it works, in three steps a listener could repeat.
- Proof, 15: a result sits next to the claim, and the source is usable. Invented proof scores 0.
- Offer, 10: deliverables are listed.
- Price and risk, 10: the price is spoken, and the risk reversal is real.
- Ask and deadline, 10: one ask, one clock time. "Friday" without a time is partial.
- Objections, 10: the two objections a skeptic would raise are answered.
- Believability, 5: a new buyer can picture the first week.

Return
1. The total and the band:
   - 90–100: ship it.
   - 75–89: rewrite the two lowest dimensions, then ship.
   - 50–74: rebuild promise, proof, and the ask before any ad spend.
   - Under 50: do not buy traffic.
2. The two lowest dimensions, the quote, why the points were lost, and a replacement line for each.
3. The single next recording instruction: what to say differently in the first 60 seconds.

Do not flatter. Do not add a dimension. Do not give points for energy or confidence.
```

---

## 3. 5-day bulk-enrollment challenge architect

```text
Architect a 5-day bulk-enrollment challenge. The price is $27 unless I set another number below. The challenge has a hard deadline. Each day produces an artifact the next day uses.

Offer this challenge sells next:
- Core offer name: <name>
- Who it is for: <reader>
- Promise: <promise>
- Price of the core offer: <price or HOLD>
- Challenge price: <$27 or other>
- Cohort close: <date and clock time, plus timezone>

Design
Day 0, orientation: the deadline, a daily time budget of 45–75 minutes, and a one-sentence version of the promise they must be able to say back.
Day 1: name the buyer and the painful job. Artifact: one sentence for each.
Day 2: promise and mechanism. Artifact: a 6-line pitch.
Day 3: proof inventory and offer stack. Artifact: a proof list and a 3-item stack. Proof they do not have stays as a labeled hole.
Day 4: deliver one piece of the result. Artifact: a sample a stranger could recognize.
Day 5: enroll into the core offer. The cart closes the same day at the clock time above. Artifact: a yes, a no, or a wait.

Also write
1. The catch-up rule: 24 hours, then that day's room closes. State it in buyer language.
2. Emails: one on the morning of each day, and one only if the artifact is unfinished that evening. Subject line and the ask. No extra "value" email.
3. The order page: promise, the five artifacts, the close time, the price, the refund rule. Refund rule is HOLD if I did not give you one; propose a rule and mark it HOLD.
4. The bridge from day 5 into the core offer, using the artifacts they already made.
5. A 7-day trial that continues the same mechanism inside the core product, one job a day:
   - Day 1 setup and a first raw artifact
   - Day 2 run the mechanism once
   - Day 3 one external signal
   - Day 4 fix what day 3 broke
   - Day 5 repeat
   - Day 6 package the result
   - Day 7 continue or cancel, with the price, the billing date, and a working cancel path on the same screen

One front door only. Do not also outline a webinar.
```

---

## 4. "AI Employee" operating manual generator

```text
Write an AI Employee operating manual for one funnel job. A manual is a role card, an SOP, and a weekly scoreboard. Use my real offer. Where a fact is missing, mark HOLD. Do not invent conversion rates.

Job: <e.g. challenge producer, pitch auditor, affiliate payouts, refund desk>
Offer sheet:
- Front door: <free training | webinar | $27 5-day challenge>
- Core offer: <name and price>
- Deadline rule: <paste>
- Refund rule: <paste>
- Affiliate: 50% of collected revenue on the front-door offer, paid after the refund window, unless I wrote a different rate here: <rate or "use 50%">

Role card
- Role name
- Outcome this role owns, in one sentence a stranger can grade
- Inputs and where they come from
- Tools
- What it decides alone
- What it stops and asks a human (money, public claims, refunds, anything sent under Tony's name)
- When it runs

SOP
- Trigger
- Numbered steps
- Definition of done
- Time box
- Failure: what happens when a step breaks, and who is told

Write a separate short SOP for each of these if they are in scope for this job: open the cart, send the daily job, close the cart, score a pitch, approve an affiliate payout, handle a refund.

Affiliate rules to include when payouts are in scope
- Unique link per member. No guessable coupon.
- A disclosure line the member can paste.
- Commission voids on refund.
- Pay after the refund window (default 14 days, or my window above).
- The referred buyer enters the same front door.
- No brand-name bidding, no unsolicited bulk email.
- A member cannot earn commission on their own purchase.

Weekly scoreboard
A table with: front-door orders or registrations, day-1 artifact completion, day-5 attendance, core enrollments, refunds, affiliate-attributed orders, pitches audited. Columns: number, this week, target, state.
State is green (on target), yellow (one intervention), or red (stop traffic until the SOP is fixed). Targets are HOLD if I did not give them. Add one empty row ready for this week.

End with the single setup task required before this employee can run the first cycle.
```
