---
name: youtube-to-skill
description: >-
  Extract a cited, testable agent skill from YouTube with youtube-to-agent,
  last30days research, and a five-step channel process. Use when turning a
  creator's videos into a SKILL.md, surveying a niche from the last 30 days,
  or installing a skill only after it passes one real business task.
metadata:
  author: Tony Grebmeier
  version: "1.0"
compatibility: >-
  Needs a shell. youtube-to-agent targets macOS or Linux with Claude Code,
  yt-dlp, FFmpeg, and Whisper. last30days is a separate install from
  github.com/mvanhorn/last30days-skill.
---

# YouTube to skill

Three systems, used in order. Research what the niche is doing now, extract a procedure with citations, compile one skill, then make it pass a real task before it is installed.

The videos stay the creator's. The skill stores the method, short quotes, timestamps, and links. It does not store full transcripts.

## Which system does what

| System | Job | Install |
| --- | --- | --- |
| [last30days](https://github.com/mvanhorn/last30days-skill) | What people actually discussed in the last 30 days. Attention, not a procedure | `npx skills add mvanhorn/last30days-skill` and follow that repo's setup. Reddit, HN, and GitHub run without keys; other sources unlock in its wizard |
| [youtube-to-agent](https://github.com/JensHeitmann/youtube-to-agent) | Turn specific videos, a playlist, or a channel into a cited skill or agent inside Claude Code | The repo's installer. It runs locally and cites each rule to a video and minute, in the form `[S2 4:12]` |
| This five-step process | Compile those notes into one `SKILL.md` you trust, with a QA loop and a live test | You are running it now |

last30days ranks engagement. It is a map of attention, not a verdict and not a transcript replacement. youtube-to-agent keeps the teacher's steps, settings, and rules, and labels anything it adds beyond the videos as its own.

Use a **skill** when the videos teach a procedure (steps, settings, checklists). Use an **agent** when they teach judgment (review this and say what to fix). Ask that question before a long extract. youtube-to-agent asks it too; answer it.

## Step 0 — Survey the last 30 days

Before you commit to a teacher, run last30days on the niche ("KDP low-content interiors", "B2B warm outbound", the tool name).

Keep from the brief:

- The repeated how-to, not the one viral take
- Creators whose long videos demonstrate screen-level steps
- Claims that contradict each other (record both; do not average them away)
- What to ignore (shorts, reaction videos, listicles with no settings)

Pick one teacher and a bounded set of long videos. Write down why you picked them in two lines. If last30days is not installed, say so and proceed from a channel the user named. Do not fake a 30-day brief from general knowledge.

## Step 1 — Pull the long videos

Prefer videos where the teacher does the work on screen. Skip shorts, recaps, and podcasts that never show a setting.

Default set: the 5–12 flagship tutorials, newest first, usually 20 minutes or longer. A single definitive video is allowed when the user names one URL.

Hand the URLs to youtube-to-agent when it is installed:

```text
Turn these videos into an agent: <urls>
```

Choose skill, agent, or both when it asks. Keep its cited draft as source material for the steps below. If it is not installed, watch or transcribe locally (yt-dlp plus Whisper) and cite timestamps yourself. Either path, you still run steps 2–5. Installing youtube-to-agent's output raw, without the live task in step 5, is not done.

## Step 2 — Log every step, setting, and rule

One row per claim. No row without a receipt.

```text
| # | Type (step / setting / rule / exception) | Claim, in the teacher's words where it is short | Video title | URL | Timestamp |
```

Log the number they used, the menu they opened, the order they insisted on, and the failure they warned about. When a later video contradicts an earlier one, keep both rows and mark the later one `supersedes #<n>`.

Anything you add that no video said gets a row with source `operator`, not a fake timestamp.

## Step 3 — Compile one skill

Write one `skills/<slug>/SKILL.md` that an agent can run without the videos open.

Frontmatter:

```yaml
---
name: <slug>
description: >-
  <what it does and when to use it, including the teacher's topic keywords>
metadata:
  author: Tony Grebmeier
  version: "1.0"
  source: <channel or playlist URL>
---
```

Body, in this order:

1. **Outcome.** What the skill produces.
2. **Use when / skip when.**
3. **Steps.** Numbered. Each step that came from a video ends with a receipt linking the video at that minute, for example `[Export settings](https://www.youtube.com/watch?v=VIDEO_ID) @ 4:12`.
4. **Settings.** Exact values in a table, each with a receipt.
5. **Conflicts.** What the later video changed.
6. **Operator additions.** Clearly marked, kept few.
7. **QA loop.** The checklist from step 4.
8. **Live task.** The task from step 5 and the result, filled in after the test.

Merge duplicate steps. Preserve order the teacher treated as load-bearing (a setting that must be changed before an export stays before the export). Cut stories, sponsor reads, and greetings.

The `name` matches the folder. The description says what it does and when to use it, in under 1024 characters.

## Step 4 — Self-check QA loop

The compiled skill must be able to grade its own output. Put this loop at the end of the skill and run it once on a dry pass before the live task:

1. List every step the draft output skipped.
2. List every setting in the output that disagrees with the settings table.
3. List every factual claim in the output that has no receipt and is not under operator additions.
4. Fail the draft if any of those lists is non-empty. Rewrite, then check again.
5. Confirm the skill tells the agent to stop when a required input is missing, instead of inventing it.

A QA loop that only says "make sure it is good" fails this step. The loop looks for missing steps, drifted settings, and uncited claims.

## Step 5 — One real business task, then install

Run the skill on one real task the user actually has (a real product, a real page, a real folder, a real campaign). A toy example does not count.

Record:

- The task in one sentence
- What the skill produced
- Which steps the human had to override, and whether the skill or the teacher was wrong
- Pass or fail

**Pass** means the output is usable with small edits and every override is now either a conflict note or an operator addition.

**Fail** means you do not install it. Fix the skill and run a different real task, or stop and report what the videos never actually specified.

Install only after a pass:

```bash
# from a checkout of the skills repo, into the project that should use it
npx skills add tonygreb/skills --skill <slug> -a claude-code
```

If the new skill lives only on a branch, install from that folder path per the `npx skills` local-path flow instead of from `main`.

## What you return

The last30days brief (or a clear "not run"), the video list, the citation table, the path of the compiled `SKILL.md`, the QA result, and the live-task pass or fail. A fail is a complete return. Do not install on a fail.
