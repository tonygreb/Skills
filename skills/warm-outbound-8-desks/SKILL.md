---
name: warm-outbound-8-desks
description: >-
  Run signal-based warm outbound across eight desks, from signal hunt through
  meeting booking, using buying signals and a LinkedIn, then Gmail, then
  WhatsApp cascade. Use when prospecting, scoring leads, enriching contacts,
  writing outreach, handling replies, or booking meetings for a named offer.
metadata:
  author: Tony Grebmeier
  version: "1.0"
---

# Warm outbound, eight desks

Work accounts that have already shown a buying signal. Silence is not a signal. A purchased bulk list is not a desk.

The cascade is fixed: **LinkedIn first, Gmail on day 14 if there is no reply, WhatsApp on day 21 if there is still no reply and a message there is appropriate.** One thread per account. Every desk writes into the same row so the next desk can see what was already said.

## The row

Create one row per account before any message goes out.

| Field | |
| --- | --- |
| Account, URL | |
| Person, role, profile URL | |
| Signal, source, date, link | |
| Score (0–100) and band | |
| Offer angle in one sentence | |
| LinkedIn touch date and outcome | |
| Gmail date (day 14) and outcome | |
| WhatsApp date (day 21) and outcome | |
| Reply summary | |
| Meeting, or closed-lost reason | |
| Do-not-contact flag | |

A do-not-contact flag ends the cascade the same day. Unsubscribe, "not interested," a legal hold, or a bounced address all set the flag.

## Compliance desk rules

These apply at every desk.

- Contact a person because of a specific, recent, public or first-party signal, or because they already have a relationship with you.
- Honor opt-outs on the first notice. Suppress the whole account, not just one channel.
- Keep outreach to the person whose role owns the problem. Do not fan out to five executives at the same company with the same note.
- WhatsApp only when the person published that number for business contact, or a thread already exists. Include a one-line way to stop ("Reply stop and I will close this.").
- No scraped personal inboxes, no evading platform limits, no fake profiles, no claimed mutual friends.
- Claims in the message must match the offer sheet. No invented results.

A signal source such as [TapLead](https://taplead.ai) (comments, job changes, hiring, competitor interest, a pricing-page visit) or a CRM intent field, a job post, a funding note, or a public complaint is an input to Desk 1. The desk still records the underlying signal in a sentence a human can check. "The tool said so" is not a sentence. This cascade's day-14 and day-21 timing is the operating rule here; if the tool's own sequence differs, follow this skill unless the user says to follow the tool.

## Desk 1 — Signal Hunt

**Input:** the offer sheet (who you help, the job you do, who is a waste of a message).

**Hunt for:** a live job post for the problem you solve, a new owner of that problem, funding or a launch that creates the problem, a tool install or a rip-out, a public complaint, a competitor's customer asking for an alternative, a content reply that states a need, a first-party event (webinar attendee, trial user who stalled).

**Output:** rows with signal, source, date, and link. Drop anything older than 45 days unless the user widens the window. Drop lookalikes ("companies like our customers") with no signal of their own.

**Handoff:** Desk 2, same day.

## Desk 2 — Lead Scoring

Score only rows from Desk 1. Quote the signal in the score note.

| Slice | Points |
| --- | --- |
| Signal strength: specific, dated, and tied to a budget or a deadline | 0–40 |
| Fit: they match the offer sheet's "for" line and fail the "not for" line | 0–30 |
| Reachability: you can name the right person and one lawful channel | 0–15 |
| Timing: the trigger is inside 45 days, or a date they published is approaching | 0–15 |

| Band | What happens |
| --- | --- |
| 70–100 | This week's cascade |
| 40–69 | One useful touch with no follow-up cascade, or hold for a stronger signal |
| 0–39 | Archive. No message |

**Handoff:** 70+ rows to Desk 3.

## Desk 3 — Enrichment

Add only what the message needs.

- Confirm the person's current role (profile or company page, with the date you checked).
- One public detail that proves you read the signal (the job post title, the sentence they wrote, the round).
- A work email only from the company site, a signature they published, or a prior thread. If you cannot find one lawfully, leave email blank and let Desk 4 run alone. Desk 5 then skips.
- A WhatsApp number only under the rule above. Otherwise leave it blank and Desk 6 skips.
- Note the timezone well enough to send inside their work morning.

**Handoff:** Desk 4 with the angle sentence filled in. The angle is the signal plus the offer, in one line, with no adjective pile.

## Desk 4 — LinkedIn Outreach

**When:** day 0 for every 70+ row.

**Shape, under 70 words:**

1. The signal, specifically, in the first sentence.
2. The relevant outcome you produce, one clause.
3. A question they can answer in a sentence, or a soft ask for 15 minutes. One ask.

If you are not connected, the connection note is that same short message, not "I'd love to add you." If a connection is pending, do not also InMail the same pitch the same day.

**Log:** date, sent / accepted / replied / no response. No response is still a completed desk.

**Handoff:** wait. Desk 5 picks the row up on day 14 only if LinkedIn has no reply and an email exists.

## Desk 5 — Email Follow-up, day 14

**When:** day 14 after the LinkedIn touch, no reply, email present, no do-not-contact flag.

**Subject:** the signal, not "quick question" and not "bumping this."

**Body, under 90 words:** remind them of the specific signal, add one proof point you are allowed to use, repeat the same ask. Link to one page that message-matches the ask. Plain text. One link. A real reply-to address. A one-line opt-out.

Do not pretend the email is a reply to a thread that does not exist.

**Log:** sent, replied, bounced, unsubscribed. A bounce or unsubscribe sets do-not-contact.

**Handoff:** Desk 6 on day 21 only when WhatsApp is allowed for this row and there is still no reply.

## Desk 6 — WhatsApp Follow-up, day 21

**When:** day 21, no reply on earlier desks, number allowed by the rule, no flag.

**Message, under 40 words:** their name, the signal in a few words, the ask, and "Reply stop and I will close this." No voice-note default, no image of a calendar, no broadcast list.

If they reply stop, set the flag and send nothing else.

**Log:** sent, replied, stopped, failed.

## Desk 7 — Reply Handling

Any reply, on any channel, jumps the row here the same day. Later desks do not fire.

Classify:

| Reply | Next move |
| --- | --- |
| Not now / not interested | Thank them in one line. Set the flag. Stop. |
| Wrong person | Ask who owns it only if they invited that. Otherwise stop. |
| Send info | Send the one page and one time suggestion. Do not send a deck dump. |
| Question | Answer the question, then the same ask. |
| Interested | Desk 8. |
| Angry or legal | Human takes the thread. No automated reply. |

**Handoff:** interested rows to Desk 8 with two time windows attached.

## Desk 8 — Meeting Booking

Offer two specific times in their timezone, plus a scheduling link as the third path. Hold 15 or 25 minutes. The invite repeats the signal and the outcome so the meeting has a point.

Confirmation message includes: time, link, the single question you will open with, and what they do not need to prepare.

If they miss it, one reschedule note. Then the row closes as no-meeting. It does not re-enter Desk 4.

After the meeting, log the outcome: next step with an owner and a date, or closed-lost with a reason. Closed-lost is not "nurture forever."

## Weekly cadence

| Weekday | Desks |
| --- | --- |
| Monday | Desk 1 and 2. New signals only |
| Tuesday | Desk 3 and 4 for everyone scored 70+ |
| Daily, 20 minutes | Desk 7 and 8. Replies outrank new sends |
| The 14th day after each LinkedIn touch | Desk 5 for that row |
| The 21st day | Desk 6 for that row |

Cap new LinkedIn touches (default 15 a day) so replies stay same-day. Lower the cap before you let Desk 7 slip.

## What you return

The offer sheet echo, the rows you created or advanced, the score math, the exact message sent or drafted at each desk, and any row you refused to contact with the reason. Messages stay drafts until the user has asked you to send them.
