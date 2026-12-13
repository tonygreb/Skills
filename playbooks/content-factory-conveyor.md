# Content factory conveyor

One conveyor for short-form (9:16) and long-form (16:9). Eight stages. A piece moves forward only when the stage's artifact exists. Skipping a stage is how a draft gets scheduled and a finished video gets reshot.

```text
Idea → Skeleton → B-roll → Recording → AI edit → Render → Approve → Schedule
```

Analytics sits after schedule and feeds the next idea. It is not a ninth stage you can hide in.

## Folder layout

```text
content/
  01-ideas/
  02-scripts/
  03-broll/
  04-recordings/
  05-edits/
  06-renders/
  07-approved/
  08-scheduled/
  analytics/
```

Each piece gets an id: `YYYYMMDD-slug`. The same id is the filename prefix in every stage so a script, a recording, and a render can be lined up without a database.

## Stage 1 — Idea

**Artifact:** `01-ideas/<id>.md` with:

- One sentence: who it is for and what they can do after watching
- The offer or lesson it serves (or "audience only," said on purpose)
- Format: short, long, or both from the same skeleton
- The proof or example it depends on, or a hole

**Gate:** the sentence is specific. "Thoughts on marketing" does not move.

## Stage 2 — Skeleton / script

**Artifact:** `02-scripts/<id>.md`.

- Hook in the first two lines (the promise, not a greeting)
- Three beats maximum for a short, matching the one action
- Long form: the same beats, expanded, plus one example and one close that points at a single URL
- On-screen text, separate from the spoken line, so captions are not a surprise
- B-roll list: each shot named as a file you can search for

**Gate:** read the hook with the sound off as on-screen text. If it does not carry the promise, rewrite before anyone records.

## Stage 3 — B-roll

**Artifact:** files in `03-broll/<id>/`, named for the shot list.

- Original footage, licensed footage, or screenshots you have the right to show
- No ripped clips from other creators, no unlicensed music beds, no customer screens you were not allowed to record
- A shot that is missing stays missing on a list in the folder's `missing.md`. Do not substitute a random stock clip and call the list done

**Gate:** every line in the script's shot list is either a file or a line in `missing.md`. Recording can still happen; the edit cannot be approved with a silent gap where proof was supposed to be.

## Stage 4 — Recording

**Artifact:** `04-recordings/<id>/` with the camera or screen master and a separate audio file when you have one.

- Record the skeleton. Improv lives in a second take, labeled `take-2`, and only replaces take 1 if you change the script to match.
- Slate the id in the first second or in the filename. Unnamed files do not enter the edit.
- Long and short can share the master. Circle the short's in and out in the script (`short-in`, `short-out`) so the edit does not rediscover them.

**Gate:** audio is intelligible on phone speakers. A master you have to "fix in post" by rewriting the hook is a new stage-2 pass, not an edit problem.

## Stage 5 — AI edit

**Artifact:** an edit project in `05-edits/<id>/` that a second person (or the same person tomorrow) can re-render. Tools, used for the job they are good at:

| Tool | Job |
| --- | --- |
| [Whisper](https://github.com/openai/whisper) (or `mlx-whisper` / `faster-whisper`) | Transcript with word timestamps for captions |
| [FFmpeg](https://ffmpeg.org) | Cut, concat, scale, loudness, captions burn-in when the caption file is already correct |
| [Remotion](https://www.remotion.dev) | Designed frames: captions with a type scale, title cards, end cards, anything that should match the brand tokens |

Whisper is the caption source. Do not ship captions that were retyped from memory.

```bash
# Transcript with word-level timestamps. Pick a model you have the hardware for.
whisper "04-recordings/<id>/master.wav" --model medium --language en --word_timestamps True --output_dir "05-edits/<id>"
```

FFmpeg does the conform. Example for a 9:16 cover crop from a landscape master, after you know the crop is the framing you want:

```bash
ffmpeg -i "04-recordings/<id>/master.mp4" \
  -vf "scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920" \
  -c:v libx264 -crf 18 -preset medium -c:a aac -b:a 192k \
  "05-edits/<id>/short-picture.mp4"
```

Loudness pass for voice, after the picture is locked:

```bash
ffmpeg -i "05-edits/<id>/short-picture.mp4" \
  -af loudnorm=I=-16:TP=-1.5:LRA=11 \
  -c:v copy -c:a aac -b:a 192k \
  "05-edits/<id>/short-loud.mp4"
```

Remotion owns the brand layer: a composition per format (`Short1080x1920`, `Long1920x1080`) that reads the transcript JSON and the script's on-screen lines. Render from the composition so a typo fix is a re-render, not a reopen of a timeline no one else can open.

Caption rules:

- The hook is on screen in the first second of a short.
- One line at a time on a phone crop. No paragraph blocks.
- Names, prices, and URLs come from the script, not from Whisper's guess. Correct those tokens in the transcript file and re-render.

**Gate:** the edit plays the script. Cuts that change the claim go back to stage 2 so the script stays the source of truth.

## Stage 6 — Render

**Artifact:** `06-renders/<id>-short.mp4` and, when needed, `<id>-long.mp4`, plus a sidecar `<id>.json`:

```json
{
  "id": "20261213-slug",
  "formats": ["short", "long"],
  "duration_sec": { "short": 42, "long": 480 },
  "caption_file": "05-edits/<id>/master.json",
  "claims": ["the one sentence from stage 1"]
}
```

Targets:

| Format | Frame | Notes |
| --- | --- | --- |
| Short | 1080×1920, H.264, AAC | Hook on screen immediately. Under the platform's current length cap; write the cap in the sidecar when a platform is chosen |
| Long | 1920×1080, H.264, AAC | Title card with the promise sentence. End card with one URL |

**Gate:** both files play from the `06-renders` folder with no project file required. The sidecar claims match the spoken words.

## Stage 7 — Approve

**Artifact:** a line appended to `07-approved/log.md`:

```text
<id> | approve | <date> | <name> | short, long
```

or

```text
<id> | return to <stage> | <date> | <name> | <one-line reason>
```

The approver checks:

- The stage-1 sentence is still true of the cut
- Proof on screen is proof you may show
- Captions match the spoken price, name, and URL
- One ask, and it matches the live offer sheet
- No music or clip you cannot license

Approval is a person. The edit tools do not approve themselves. A return names the stage that has to move again. Fixing a caption happens in stage 5 and re-renders; it does not get patched in the scheduler.

## Stage 8 — Schedule and analytics

**Artifact:** a row in `08-scheduled/calendar.md`:

```text
| id | format | platform | publish at (timezone) | url after live | primary number |
```

Schedule only from `07-approved`. The publish time includes a timezone.

After it is live, add the URL. Seven days later, write one number into `analytics/<id>.md`: the number you said mattered at stage 1 (views are allowed only if you wrote "views" there on purpose; otherwise use saves, replies, click-throughs, or enrollments).

**Gate to the next idea:** the analytics note names whether the hook carried the promise. That sentence is the first line of the next `01-ideas` file in the same series. A piece with no analytics note does not get a sequel.

## Weekly run

| Day | Move |
| --- | --- |
| Monday | Stage 1 and 2. A week of skeletons, not a week of ideas in a notes app |
| Tuesday | Stage 3 and 4 for the pieces whose skeletons passed |
| Wednesday | Stage 5 and 6 |
| Thursday | Stage 7. Returns go back the same day |
| Friday | Stage 8, plus analytics notes that are due from last week |

A piece may sit. It may not skip. If the week only has time for one piece, run one piece through all eight stages rather than eight pieces through stage 1.
