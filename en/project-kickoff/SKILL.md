---
name: project-kickoff
description: Use only on explicit invocation (Pi /skill:project-kickoff, opencode /project-kickoff), never on your own. Phase 3 of 3 of project planning - generate a self-contained kickoff prompt plus start commands for Pi and opencode for every part of a split project. Works in stages; the same command continues the work.
disable-model-invocation: true
license: MIT
---

# Project Kickoff (phase 3 of 3)

For every part you write a file `KICKOFF.md`. The user hands it to a **freshly started
agent in the target folder**. That agent knows nothing except this prompt and the
contents of the target folder. **You build nothing.**

## Reading and writing (always apply)

- **Read only:** the folder `<name>/` and the files in this skill's `references/`. Do not
  read or search the planning workshop: the user's own notes in the planning root (e.g.
  concept or findings files), the `skills/` folder, other projects' plans, and settings
  folders such as `~/.config`, `~/.agents`, `~/.pi`.
- **Write files only with the write or edit tool**, never via bash (no `cat <<EOF`, no
  `echo … >`, no script). This also applies when the same fix is needed in several files:
  then one edit per file. Use bash only for reading (`ls`, `cat`, `head`, `grep`), for
  `git` and for the self-check.
- **Whatever a later session needs goes into a file**, never only into your reply.
- **After a compaction** (the earlier conversation has been replaced by a summary), first
  re-read `OVERVIEW.md` and the files of this stage. Do not fill in anything from memory.

## Stages
The kickoff prompts together are too large for one session. You therefore write **at
most four kickoff prompts per session**, always with the same command:
- If kickoff prompts are still missing: write the next ones (at most four), check, commit,
  stop.
- Once the last kickoff prompt is written: add the start commands to `OVERVIEW.md` in the
  same stage (step 3).
- If all kickoff prompts and the start commands exist: ask whether anything should be
  revised.

## Step 1: Check prerequisites
- Planning root = current working directory. Get its **absolute path** with `pwd`; you
  need it for the start commands.
- **Right start folder?** If the working directory itself contains a `DESIGN.md`,
  `OVERVIEW.md` or `part-NN/` folders, you are inside a project's planning folder instead
  of the planning root. Then **stop** and say: "Please end this session and restart it in
  the parent folder `<absolute path of the parent folder>`." Do not continue from here.
- Read `<name>/OVERVIEW.md`. If it does not say `Planning state: checked`, stop and say
  that phase 2 is not finished yet (Pi `/skill:project-split <name>`, opencode
  `/project-split <name>`).
- Check that every part in the overview has a `<name>/part-NN/PLAN.md`. If anything is
  missing, stop and name the gap.
- Find out which `part-NN/KICKOFF.md` already exist and tell the user which ones you
  write in this session.
- For the last part only: read the "Acceptance" section in `<name>/DESIGN.md`.

## Step 2: Write the kickoff prompts
Read `references/KICKOFF-template.md`. For each part write `<name>/part-NN/KICKOFF.md`:
- Fill in every placeholder. **No `<…>` may remain.**
- Insert the **complete content** of `part-NN/PLAN.md` at the marked place, verbatim, not
  shortened. The agent should not need to read anything outside the target folder for its
  task (exception: checks the plan explicitly requires).
- **Part 01:** the "First" section contains the git setup (see template).
- **From part 02 on:** the "First" section requires reading
  `planning/HANDOVER-part-<NN-1>.md` first and checking that tag `part-<NN-1>` exists.
- **Last part:** add the overall acceptance from the design to "End of part" so that it
  can be **checked without the design**: every criterion written out, no references to
  sections or tables of `DESIGN.md` (it is not in the working folder).
- **Project type documentation:** insert rule 8 of the working rules; for software leave
  out the marker together with rule 8.
Check and commit each kickoff prompt (step 4) before writing the next one.

## Step 3: Add start commands to OVERVIEW.md (last stage)
Replace the "Start commands" section in `<name>/OVERVIEW.md` with the following block,
using the absolute path from step 1 and the target folder from the design. For part 01:

````markdown
## Start commands

Every command is a single line: paste it, press Enter.

Part 01, with Pi:
```bash
mkdir -p <target_folder> && cd <target_folder> && pi @<planning root>/<name>/part-01/KICKOFF.md
```
Part 01, with opencode:
```bash
mkdir -p <target_folder> && cd <target_folder> && opencode --prompt "$(cat <planning root>/<name>/part-01/KICKOFF.md)"
```
````

For each further part, the same two commands without `mkdir -p <target_folder> && `,
preceded by the note: "Start only when part <NN-1> is done (and reviewed by the review
model, if planned)." `cd` and the agent are deliberately on **one** line: that way the agent
cannot start in any folder other than the target folder.

## Step 4: Self-check
Per kickoff prompt:
- No `<…>` placeholder from the template left?
- Does it contain the full plan of its part, character for character? Check with
  `grep -F` that the first and the last line of `part-NN/PLAN.md` are in the kickoff
  prompt.
- No foreign script characters:
  `grep -nP '[\x{0400}-\x{04FF}\x{0600}-\x{06FF}\x{3000}-\x{30FF}\x{4E00}-\x{9FFF}\x{AC00}-\x{D7AF}\x{FF00}-\x{FFEF}]' <file>`
  → expected: no output.
For the start commands (last stage):
- Check each part with `grep -c 'part-NN/KICKOFF.md' <name>/OVERVIEW.md` → `2` (one
  line for Pi, one for opencode).
- Do **not** search the commands as whole lines (`grep -Fx '… pi @…'`) and never with
  patterns over program names (`pi`, `opencode`, `bash`, `sh`): security rules block
  program calls even as text in a search pattern. The review model or the user checks
  the whole lines.
- Paths absolute? Every command a single line with `cd <target_folder> && `?

## Step 5: Commit and finish each stage
`git add <name>/ && git commit -m "<name>: kickoff prompts NN–MM"` (in the last stage
`… and start commands`). No tag. Before replying, read `git log --oneline -5` and
`<name>/OVERVIEW.md` (line `Planning state:`) again, even if you think you remember, and
name only what is there. Reply:
- if kickoff prompts are still missing:
  > Kickoff prompts NN–MM written. Next step: start a **new session** in
  > `<planning root>` and repeat **the same command**: in Pi
  > `/skill:project-kickoff <name>`, in opencode `/project-kickoff <name>`.
- after the last stage:
  > Planning complete. Start part 01 in a terminal with one of these lines:
  > <both start commands for part 01 from the overview>
  > The start commands in `OVERVIEW.md` are only checked by part number; the review model
  > or you check the whole lines.

  If the design plans a review by the review model before kickoff, add:
  > According to the design, the review model (<review model from the design>) reviews
  > before part 01 starts.

## Do not
- **Never rephrase or work around** a block by a security rule (e.g. another command,
  another path, a detour via `cd`). Stop, tell the user about **every** attempt
  (including the blocked ones) and ask them.
- Search for program names (`bash`, `sh`, `pi`, `opencode`), not even as text in a `grep`
  pattern: security rules block that like a call.
- Do not create files outside `<name>/`, not even for trying things out or in `/tmp`.
  Recalculate only without files (e.g. `python3 -c` with a list of names).
- Create the target folder or change anything in it.
- Change the plans' content. If you notice a mistake, tell the user.
- Start or implement any part yourself.

---
Stop conditions and progress ledger based on "executing-plans" from obra/superpowers
(MIT, Jesse Vincent). See the skill repository's NOTICE.md.
