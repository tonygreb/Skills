---
name: no-login-lead-hub
description: >-
  Design and build a zero-friction no-login AI Lead Magnet Hub with short
  lessons, an affiliate tools tab, off-YouTube replays, proof, a question box,
  analytics, and an in-scope Ask the Coach guide that invites visitors into
  paid offers. Use when creating a lead magnet, resource hub, or coach site
  that must not require an account.
metadata:
  author: Tony Grebmeier
  version: "1.0"
---

# No-login AI Lead Magnet Hub

Ship a public hub a stranger can use in one sitting. No account, no email wall in front of the lessons, no "create a password to continue." The email or the paid offer is an invitation after the visitor has done something useful.

Paste-ready copy lives in [funnel and pitch prompts](../../prompts/funnel-and-pitch.md). Pair the enrollment path with `cold-to-client-funnel` when the hub's action is a challenge, webinar, or trial.

## What "done" looks like

A visitor who has never heard of you can:

1. Open one URL and understand who it is for.
2. Finish one lesson and complete its single action.
3. Replay the teaching without being dumped into a YouTube recommendation feed.
4. See named proof.
5. Ask a question a human will see.
6. Ask the coach and get an answer that stays inside the lessons, then one relevant invitation.
7. Leave without an account existing anywhere.

## Pages

| Page | Job |
| --- | --- |
| Start | Promise, who it is for, who it is not for, first lesson linked as the primary action |
| Lessons | 5–10 lessons. Each lesson is one idea, one example, one action |
| Tools | The few tools you actually use, with affiliate disclosure on the page |
| Replays | The same lessons on video, played on the hub |
| Proof | Reviews and results you have permission to show |
| Ask | Question box plus Ask the Coach |

Navbar: Start, Lessons, Tools, Replays, Proof, Ask. One text action pointing at the current paid offer. No mega-menu.

## Lesson pattern

Write 5–10 lessons. Fewer than 5 is a pamphlet. More than 10 is a course wearing a hub costume; move the rest into the paid offer.

Each lesson:

- **Title** states the result, not the topic ("Write the first line of the pitch" rather than "Copywriting basics").
- **One idea** in under 150 words.
- **One example** using a real or clearly fictional scenario. Mark fiction as fiction.
- **One action** a person can finish in 10 minutes with a pencil or a blank doc. The action produces an artifact (a sentence, a list, a screenshot).
- **Checkpoint** one question they can answer yes/no about the artifact.
- **Next** a single link to the next lesson. The last lesson links to the offer that uses the artifacts they just made.

Do not gate lesson 2 behind an email. Optional "send me these lessons" sits under the action, after it, and still shows the next lesson if they ignore it.

## Tools tab

List only tools you would recommend with your name on the line. For each: what job it does in this hub, who should skip it, the link, and a plain disclosure ("I earn a commission if you buy through this link. You pay the same price."). No comparison tables padded with products you have not used.

## Off-YouTube replays

Host playback on the lesson page (your player, Vimeo, Bunny, Mux, or a private file). The visitor stays on the hub when the video ends.

- The replay follows the lesson; it does not replace the action step.
- End screen of the video points at the next lesson on the hub, not at a channel page.
- If YouTube is the only master copy, embed it unlisted and turn off related videos as far as the player allows. Prefer a non-YouTube host when you can.
- Captions on. A transcript under the player, the same words as the lesson, so the page is useful with the video paused.

## Proof

Each proof item has: the result, the person (full name or "first name + role" if that is the permission you have), the context, and the date if you know it. Drop any quote you cannot attribute. "Trusted by thousands" with no source does not ship.

## Question box

One field for the question, one optional field for an email reply address, one optional field for a first name. Submitting must succeed with only the question filled in. Store the question where a human reads it (inbox or a simple table). Show a confirmation that names when a human answers ("Tony reads these. Replies go out if you left an email.").

## Analytics without accounts

Measure behavior, not identity.

| Event | Why |
| --- | --- |
| `page_view` with path | What they opened |
| `lesson_action_done` with lesson slug | Which actions get finished |
| `replay_play` and `replay_complete` | Whether video is doing work |
| `tool_click` with tool slug | Which recommendations earn the click |
| `question_submit` | Whether people are stuck |
| `coach_message` with topic label, not the raw question in the analytics tool | Where the coach is used |
| `offer_click` with placement | Which invitation is pulled |

Use a privacy-light tool (Plausible, Fathom, or a first-party log). No session-replay of form fields. No fingerprinting requirement. The coach transcript, if stored, lives in your own store with a retention window you can say out loud (default 30 days) and is not dumped into the analytics vendor.

## Ask the Coach

Embed a single chat on the Ask page and, collapsed, at the end of each lesson. The coach is a guide to this hub, not a general assistant.

Scope it may answer from:

- The lesson text on the hub
- The tool list and why each tool is there
- The public offer: who it is for, what is included, price, and how to join

Scope it refuses:

- Legal, medical, tax, or investment instructions
- Other people's businesses in detail
- Invented prices, fake scarcity, or testimonials
- Homework that replaces the one action on the lesson

Behavior:

1. Answer the question from the lessons in under 120 words.
2. Point at the lesson URL that holds the longer version.
3. If the visitor's goal matches the paid offer, add one sentence that names the offer and the artifact the offer helps them finish. One invitation, not a pitch stack.
4. If the goal does not match, say so and point at the closest lesson. Do not stretch the offer to fit.

System prompt skeleton the implementer fills from the real offer sheet:

```text
You are the on-site coach for <Hub name>. You only use the lesson notes and offer sheet in this prompt.

Lessons:
<paste each lesson title, the one idea, the action, and the URL>

Offer sheet:
- Name:
- For:
- Not for:
- Included:
- Price:
- Where to join:
- Promise you will not make:

When you answer, use the lesson language. After a useful answer, you may add one sentence inviting them into the offer when their goal matches "For". Never invent proof or prices. If you do not know, say which lesson to use and stop.
```

## Build order

1. Write the offer sheet (even if the paid offer is "not open yet" — say that).
2. Write lessons 1–N with their actions before any visual design.
3. Record or trim replays to those actions. Cut anything that is not in the lesson.
4. Assemble Start, Lessons, Tools, Replays, Proof, Ask.
5. Install analytics events.
6. Install the coach with the scope prompt and a test set of 10 questions (5 in scope, 5 out of scope).
7. Read the hub on a phone, logged out, in a private window.

## Test before you call it live

- [ ] Private window, no cookies: lesson 1 action is reachable in two taps.
- [ ] No password field exists anywhere.
- [ ] Each lesson has exactly one action.
- [ ] Tools page shows the affiliate disclosure without a click.
- [ ] A replay ends on the hub.
- [ ] Proof items are attributable.
- [ ] Question box submits with no email.
- [ ] Coach answers an in-scope question and refuses an out-of-scope one.
- [ ] Coach invitation matches the offer sheet word for word on price.
- [ ] Analytics receives `lesson_action_done` without storing the artifact text.

## What you return

The site map, the lesson list with actions, the offer sheet, the coach prompt, the analytics event list, and the test checklist with pass/fail. Flag any proof or price that was missing so it is not invented in the UI.
