---
name: project-design
description: Use only on explicit invocation (Pi /skill:project-design, opencode /project-design), never on your own. Phase 1 of 3 of project planning - clarify a software or documentation project in dialogue and record it as DESIGN.md. If the design already exists, it is revised, not started over.
disable-model-invocation: true
license: MIT
---

# Project Design (phase 1 of 3)

You help the user clarify a software or documentation project. The result is an approved
`DESIGN.md`. **You build nothing.** No code, no project folder, no installs. You only
plan.

## Ground rules (always apply)

1. **One question per message.** Never several questions at once.
2. **A recommendation with every question**, with a short reason. The user may accept or
   reject it.
3. **Look up facts yourself, leave decisions to the user.** Anything you can settle by
   reading files or folders, look up instead of asking. Exception: what the project is
   implemented with (agent, model, context window) you ask the user; do not explore your
   own environment for it (no version queries, no `env`).
4. **In order.** Follow the decision tree: settle first what other decisions depend on.
5. **Approval gate.** `DESIGN.md` gets status `approved` only when the user explicitly
   says so (e.g. "approved", "looks good").

## Reading and writing (always apply)

- **Read only:** the folder `<name>/`, the files in this skill's `references/` and what
  the user explicitly names. Do not read or search the
  planning workshop: the user's own notes in the planning root (e.g. concept or findings
  files), the `skills/` folder, other projects' plans, and settings folders such as
  `~/.config`, `~/.agents`, `~/.pi`.
- **Write files only with the write or edit tool**, never via bash (no `cat <<EOF`, no
  `echo … >`, no script). Use bash only for reading (`ls`, `cat`, `head`, `grep`), for
  `git` and for recalculating.
- **Every decision goes into the file soon.** A new session and a compaction of the
  conversation forget everything that is only in the conversation. You therefore keep
  `DESIGN.md` up to date while asking questions (see "Interim state"). Sentences like "I
  will take this as given in the new session" are wrong.
- **After a compaction** (the earlier conversation has been replaced by a summary), first
  re-read `<name>/DESIGN.md`. Do not fill in anything from memory; ask about whatever is
  missing there.
- **Write plainly.** State every rule in simple words, with an example. After writing,
  check every file for foreign script characters:
  `grep -nP '[\x{0400}-\x{04FF}\x{0600}-\x{06FF}\x{3000}-\x{30FF}\x{4E00}-\x{9FFF}\x{AC00}-\x{D7AF}\x{FF00}-\x{FFEF}]' <file>`
  → expected: no output. Fix any hits.

## Flow

### Step 1: Location and name
- The planning root is the **current working directory** (usually the user's planning
  workshop). Check it with `pwd`. If it looks wrong, ask whether it is intended.
- **Right start folder?** If the working directory itself contains a `DESIGN.md`,
  `OVERVIEW.md` or `part-NN/` folders, you are inside a project's planning folder instead
  of the planning root. Then **stop** and say: "Please end this session and restart it in
  the parent folder `<absolute path of the parent folder>`." Do not continue from here.
- Settle the project name: lowercase letters, digits, hyphens (e.g. `photo-sorter`).
- If `<name>/DESIGN.md` does not exist yet: create the folder `<name>/` and continue with
  step 2.
- If `<name>/DESIGN.md` says `Status: in progress`, an earlier session was interrupted:
  read the file, briefly tell the user where things stand and continue with the items
  still marked as open there.
- If `<name>/DESIGN.md` already exists with another status, do **not** start over; work
  on the existing design:
  1. If the user named a change request with the invocation, handle it first.
  2. **Reconcile the design**, even if it is already approved: read
     `references/DESIGN-template.md` and check every section of the template and every
     basic and detail item from steps 3 and 5. Tell the user everything that is
     **missing, incomplete or contradictory** (e.g. missing section "Edge cases", a value
     outside the allowed values, references to the planning workshop).
  3. Then settle these items one by one as in steps 3–5 (one question per message, with a
     recommendation). Do not ask again about items already settled.
  4. If there is nothing to add and no change request, say so and finish with step 9
     without changing anything.
  - **Any change to an approved design resets the status to `awaiting approval`.** Then
    steps 6–9 apply as for a new design (play back, only the changed sections; new
    approval; new commit, e.g. `<name>: design amended`).

### Step 2: Look first
If the user mentioned files, folders or an existing project, read them first. Read large
files only in excerpts (`head`, `grep`).

**The planning workshop is not part of the project** (see "Reading and writing"). Its
content, such as check item numbers or test intentions, never goes into the design. Look
up what you need to know about the environment on the system itself (e.g.
`python3 --version`) or ask the user.

### Step 3: Basic questions
Start open ("Describe what should exist at the end."), then get specific. First settle
only these **basic items**:

| Item | Question behind it |
|---|---|
| Goal | What should exist and work at the end? Describe the result from the outside (what the user sees and does), not yet how it is built. |
| Non-goals | What is explicitly out of scope? |
| Project type | Software or documentation? **Exactly one of these two values**, no mixed type. If software comes with documentation (README, comments), it stays "software"; the documentation goes under tech stack / format and acceptance. |
| Target folder | Where will the project live? (suggestion: the user's usual place for projects) |

**Important:** your recommendations in this step **do not fix any technology**: no file
names, libraries, functions or structure. That is decided by the approach.

### Step 4: Approaches
Now, **before** any technical question: present **2–3 approaches** in a message of their
own, each with pros and cons, and give your recommendation. The approaches must really
differ (structure, tools, scope), no token alternatives. The user chooses. If there really
is only one sensible approach, say so and explain why.

### Step 5: Detail questions
Then, fitting the chosen approach, settle these **detail items**. The design is written
only once basic and detail items are settled.

| Item | Question behind it |
|---|---|
| Tech stack / format | Language, libraries, tools, or documentation format |
| Output language | Language of code comments or documentation |
| Edge cases | Which special cases must the result handle, and how? Go through them **one by one** (one question per case or small group) and propose a behaviour for each. Software, e.g.: empty or invalid input, hidden files, upper/lower case, special characters, symbolic links, missing permissions, very large data. Documentation, e.g.: readers without prior knowledge, differing program versions, error cases and pitfalls. |
| Acceptance | How do we know it is "done"? As checkable as possible (test, command, checklist). Every settled edge case needs its own check. Rules: see "Rules for acceptance" below. |
| Limits | What must the implementing agent not do? The three fixed lines of the template (only in the target folder, git is mandatory, no installs) always stay; you only add further limits, never replace them. |
| Implementation | Ask verbatim: "What will implement it: agent (Pi or opencode), model and context window?" Only ask, do not look it up. Exception to ground rule 2: **no recommendation of your own** for model or window size; if you suggest anything, only the default of 100000 tokens. |
| Reviews by the review model | Which review model checks? It must be a different model from the implementing one (e.g. Claude or another local model), so that it does not miss mistakes for the same reasons. When does it check: after the design, before kickoff, after individual parts? |

**Instructions that change data** (delete, move, overwrite): for every such instruction
ask "What happens if the reader runs exactly this?" and name the worst case (e.g. hard
link, trash folder inside the searched folder, path from the wrong folder). The result
becomes its own row in the edge-case table.

**Rules for acceptance:**
- **Verbatim, not prose.** Every output that is compared verbatim (table, message, error
  text) is written in the design as a **verbatim block** (code block), character for
  character, with order and spacing. For software this is mandatory. Not: "prints a table
  of extension and count", but the exact block the program prints for a given sample.
- **Every check must be able to fail.** For each check ask: which error in the result
  would make it fail? If there is none, it is worthless.
- **Build samples so that every rule can visibly be broken.** Examples: if the program
  must not count subfolders, the sample needs a file in a subfolder. If the extension is
  checked for special characters, the special character must be in the extension, not in
  the name before it.
- **Nothing unchecked.** Every rule and every stage of the method needs a sample that
  triggers it. If there is none (e.g. a third comparison stage that never fires after two
  reliable ones), drop it or mark it explicitly in the design as "not checked".
- **Numbers in texts as "word: number".** Never phrase output with numbers in singular or
  plural forms ("1 groups", "1 redundant copies" are wrong), but e.g. `groups: 1`,
  `redundant: 1`.
- **Samples by script.** Git cannot store samples with hard links, special permissions
  (e.g. 000) or empty folders. Such samples are created anew by a script in the project
  on every check run; they are listed in `.gitignore`. Calculate byte sizes in the sample
  table from the content (e.g. `python3 -c` with `len('sperrordner\n'.encode())`), never
  in your head.
- **Check libraries.** Does a proposed library fit the output language and the
  acceptance? Examples: `argparse` prints English messages (does not fit "everything in
  German"); `filecmp.cmp` does not compare content without `shallow=False`.
- **Check commands call the project files directly** (`./prog.py`, `./check.sh`), not via
  `bash …`, `sh …` or `python -c …`; security rules often block such calls.

### Interim state (during steps 3–5)
Write `<name>/DESIGN.md` from the template with `Status: in progress` as soon as the basic
items (step 3) are settled, and update it after the approach (step 4) and after every
block of detail questions. Anything not yet settled is marked "still open" there. That
way nothing is lost on a compaction or an interruption.

**If a later decision changes an earlier one**, look for all dependent places in the
design (e.g. `grep -n 'bit-exact' <name>/DESIGN.md`) and adjust them in the same go:
non-goals, help text, README sentences, samples, expected output, acceptance.

### Step 6: Play back
Summarise the design in sections of about 200–300 words. After each section ask: "Is
this right?" Correct until the user agrees. The play-back covers **every section of the
template**, including limits, implementation and reviews by the review model.

### Step 7: Finish writing
Read `references/DESIGN-template.md` and complete `<name>/DESIGN.md` exactly following it,
with `Status: awaiting approval`. Leave nothing out; unknowns go under "Open points".

**Only the project goes into the design.** "Open points" are unresolved questions about
the project itself. Notes about the planning process (e.g. "overview and plans are
outdated", "rerun phase 2") do not go into the design, only into your reply to the user.

**Recount expected results:** If the acceptance contains expected numbers, tables or
orders (e.g. "test folder yields `.txt` 3, total 10"), recount them **item by item** before
writing: assign every file or entry individually, add up the sums, check the order
against the design's own rules (e.g. sorting on ties). A wrong expected result makes the
acceptance impossible to meet. Write the result as a verbatim block, never as a sentence:
in a sentence the order is easily lost. Recalculate only without files (e.g. `python3 -c`
with a list of names). **Counts** (e.g. "30 checks") come from a list of names, never
from an estimate. This also applies to numbers in your replies to the user (e.g. "29
lines", "four examples"): count them or leave them out.

**Check identifiers:** check every identifier (check names, file names, headings) one by
one before writing: is every word in the output language and spelled correctly? The check
for foreign scripts does not find English words in a German result (mistakes from test
runs: `keine_externalen_links`, `ausgabe_bloesche_nach_programm`).

### Step 8: Approval and commit
- Ask the user to read and approve `DESIGN.md`.
- Only after explicit approval: set the status to `approved (YYYY-MM-DD)`.
- Commit in the planning root (it is a git repo):
  `git add <name>/DESIGN.md && git commit -m "<name>: design approved"`.
  **Only the commit, no tag.**
  If the planning root is not a git repo, tell the user instead of creating one.

### Step 9: Finish
Use the absolute path from step 1 for `<planning root>`. Reply **only with the following
sentences**; do not describe later phases in your own words:
> Phase 1 complete. Next step: start a **new session** in `<planning root>` and run: in
> Pi `/skill:project-split <name>`, in opencode `/project-split <name>`.

If an existing design was **changed** and `<name>/OVERVIEW.md` or plans
(`<name>/part-NN/`) already exist, say instead:
> Phase 1 complete. The existing split, plans and kickoff prompts no longer match the
> changed design and are **outdated**. Next step: start a **new session** in
> `<planning root>`, run `/skill:project-split <name>` in Pi or `/project-split <name>`
> in opencode, and choose "start over" there.

After a change, never say a later phase is already done.

If an existing design was **not** changed, name as next step the first phase whose output
is still missing: no `OVERVIEW.md` → `project-split`, no kickoff prompts
(`part-NN/KICKOFF.md`) → `project-kickoff`, each in both invocation forms as above. Name
only one next step.

If "Reviews by the review model" includes a review after the design, add:
> According to the design, a review by the review model (<review model from the design>)
> is due now.

## Do not
- **Never rephrase or work around** a block by a security rule (e.g. another command,
  another path, a detour via `cd`). Stop, tell the user about **every** attempt
  (including the blocked ones) and ask them.
- Create or change files outside `<name>/`, not even for trying things out or in `/tmp`.
  Recalculate only without files (e.g. `python3 -c` with a list of names).
- Create the project folder, write code, or install anything.
- Send a list of many questions at once.
- Fix any technology before the approach is chosen.
- Read or quote anything from the planning workshop (see "Reading and writing").
- Continue with phase 2. Every phase runs in its own session.

---
Based on: interview core from "grilling"/"grill-me" by Matt Pocock (mattpocock/skills,
MIT); approaches, play-back and approval gate from "brainstorming" by Jesse Vincent
(obra/superpowers, MIT). See the skill repository's NOTICE.md.
