---
name: safe-folder-organizer
description: >-
  Sort a local folder by file contents into a few useful folders with
  descriptive names. Park uncertain files in Review, never delete or
  overwrite, and write an undo log of original names and locations. Use when
  organizing downloads, a messy project folder, or scheduling a weekly tidy.
metadata:
  author: Tony Grebmeier
  version: "1.0"
compatibility: >-
  Local filesystem access on the machine that holds the folder. Optional
  weekly run uses the host scheduler (cron, launchd, or Task Scheduler).
---

# Safe folder organizer

Tidy one folder by what the files contain. Leave a log that can put every file back. The safety rules outrank a cleaner tree.

## Safety rules

1. **Never delete.** Not files, not folders, not duplicates. Duplicates stay, side by side, with names that tell them apart.
2. **Never overwrite.** If the destination path exists, do not replace it. Disambiguate the new name. If you still cannot do that safely, send the file to `Review`.
3. **Uncertain means `Review`.** Unreadable, mixed, encrypted, or "I am guessing" all go to `Review` with a reason.
4. **Log before the move is final.** Every rename and every move has a row written in the undo log. A move that fails to log gets moved back.
5. **Stay inside the root the user named.** No reorganizing of parent folders, home directories, or system paths. Refuse `/`, `$HOME`, `/etc`, `/usr`, and a drive root unless the user names a specific subfolder and confirms that broader root in the same request.
6. **Dry-run first** on any folder you have not organized before, and any folder with more than 200 files. Show the plan. Apply it only after the user accepts, unless they already said "apply" in the same request.

## Before you touch anything

1. Confirm the root path and that you can write there.
2. Create `<root>/Review` and `<root>/_organizer/undo-log.jsonl` if they do not exist. The log folder starts with an underscore so it sorts away from the useful folders and is never a sort destination.
3. If an undo log already exists, append. Do not truncate it.
4. Snapshot the current file list (relative path, size, modified time) into `<root>/_organizer/before-<timestamp>.txt` so the dry-run has a witness.

## Choose a few folders from the contents

Read enough of each file to know what it is (type, title, first heading, first page, or a short text sample). Ignore the current filename when it is `download (17).pdf`.

Propose **at most seven** destination folders, named for this root's actual contents. Examples of good names: `Client contracts`, `Tax 2026`, `Course videos`. Examples of bad names: `Misc`, `Documents`, `New folder`, `Other` (use `Review` for other).

A folder that would contain one file should not exist. Leave that file where a broader folder still tells the truth, or put it in `Review` if forcing a category would lie.

Show the proposed folders and the count in each. Then stop if this is a dry-run.

## Filenames

Rename only when the current name hides the contents. Pattern:

```text
YYYY-MM-DD_short-topic.ext
```

Use a date that is in the document (invoice date, recording date). If no date is in the contents, omit the date rather than using today's date as if it were the document's. `short-topic` is a few words from the contents, in lowercase with hyphens.

Keep the original extension. Do not "fix" an extension you are unsure of; send the file to `Review`.

Collisions: append `-2`, `-3`, and so on before the extension. Never replace the file that already has the name.

## The move

For each file:

1. Decide destination folder, new filename, and a one-line reason.
2. If confidence is low, destination is `Review` and the filename can stay as-is.
3. Append a JSON line to the undo log **first**:

```json
{"ts":"2026-12-13T15:04:00Z","from":"root/download (3).pdf","to":"root/Client contracts/2026-11-02_acme-sow.pdf","reason":"SOW titled Acme, dated 2026-11-02"}
```

Paths are relative to the root. Store the original name and the original location in `from`.

4. Move (rename) within the same volume. If the move fails, append a row with `"error"` and leave the file in place.
5. Do not change file bytes. No recompress, no format conversion, no metadata rewrite in this skill.

Skip anything under `_organizer/` and skip the `Review` folder's existing files on later runs unless the user asks you to re-sort `Review`.

## Undo

Read the log from the bottom. For each successful row that has not been undone:

1. If `to` still exists and `from` does not, move `to` back to `from`.
2. If `from` now exists, stop that row and report it. Do not overwrite.
3. Append an undo row rather than deleting the original row:

```json
{"ts":"...","undo_of":"<ts of original>","from":"...","to":"...","result":"restored"}
```

Support "undo the last run" by restoring only rows with a timestamp at or after the run id you were given.

## Weekly schedule (off unless asked)

When the user asks for a weekly tidy, schedule a dry-run, not a silent apply.

- Write a small script that runs this skill's dry-run on the named root and writes `<root>/_organizer/weekly-<date>.txt`.
- Schedule it weekly at a time they choose. Example cron, Sundays at 17:00 local:

```cron
0 17 * * 0 /usr/bin/env bash /absolute/path/to/weekly-dry-run.sh
```

- The script does not move files. The user applies a plan in a session where they can read it.
- Removing the schedule is a one-line delete of that cron, launchd plist, or task. Document the exact remove command in `_organizer/schedule.txt`.

## What you return

The root, dry-run or applied, the folder list with counts, how many files went to `Review` and the reasons grouped, the undo log path, and any path you refused to touch. After an apply, include one restore command or the undo steps for the run you just wrote.
