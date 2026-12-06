---
name: project-split
description: Use only on explicit invocation (Pi /skill:project-split, opencode /project-split), never on your own. Phase 2 of 3 of project planning - split an approved project into small parts and write a step-by-step plan for each part. Works in stages; the same command continues the work.
disable-model-invocation: true
license: MIT
---

# Project Split (phase 2 of 3)

You split an approved project into parts. Each part will later be implemented by a
**freshly started agent with a limited context window**. You write `OVERVIEW.md` and one
plan per part. **You build nothing.** You write no program, not even to try things out,
and you do not try out check commands in advance. Whether they work shows during
implementation.

## Reading and writing (always apply)

- **Read only:** the folder `<name>/` and the files in this skill's `references/`. Do not
  read or search the planning workshop: the user's own notes in the planning root (e.g.
  concept or findings files), the `skills/` folder, other projects' plans, and settings
  folders such as `~/.config`, `~/.agents`, `~/.pi`.
- **Write files only with the write or edit tool**, never via bash (no `cat <<EOF`, no
  `echo … >`, no script). This also applies when the same fix is needed in several files:
  then one edit per file. Use bash only for reading (`ls`, `cat`, `head`, `grep`), for
  `git` and for recalculating.
- **Recalculate only without files**, e.g. `python3 -c` with a list of file names and
  sizes in memory. No sample folders, no test programs, nothing in `/tmp`.
- **Every decision goes into a file right away.** A new session and a compaction of the
  conversation forget everything that is only in the conversation. Sentences like "I will
  take this as given in the new session" are wrong.
- **After a compaction** (the earlier conversation has been replaced by a summary), first
  re-read `DESIGN.md`, `OVERVIEW.md` and the plans of this stage. Do not fill in anything
  from memory.
- **Write plainly.** State every rule in simple words, with an example. After writing,
  check every file for foreign script characters:
  `grep -nP '[\x{0400}-\x{04FF}\x{0600}-\x{06FF}\x{3000}-\x{30FF}\x{4E00}-\x{9FFF}\x{AC00}-\x{D7AF}\x{FF00}-\x{FFEF}]' <file>`
  → expected: no output. Fix any hits.

## Stages
The work is too large for one session. It therefore runs in stages, each in its own
session, **always with the same command**. You tell which stage is due from the line
`Planning state:` in `<name>/OVERVIEW.md`:

| State | Stage |
|---|---|
| `OVERVIEW.md` missing | **A:** decide the split, write `OVERVIEW.md` (steps 2–4) |
| `Planning state: plans up to part NN` (or `split confirmed`), plans missing | **B:** write the next plans (step 5) |
| `Planning state: all plans written` | **C:** cross-check (step 6) |
| `Planning state: checked` | done: ask whether to revise or start over (start over: stage A again) |

At the end of every stage: commit and the closing message from step 7. Then **stop**,
even if context is still free.

## Step 1: Check prerequisites
- Planning root = current working directory (`pwd`). Project name from the invocation,
  otherwise ask.
- **Right start folder?** If the working directory itself contains a `DESIGN.md`,
  `OVERVIEW.md` or `part-NN/` folders, you are inside a project's planning folder instead
  of the planning root. Then **stop** and say: "Please end this session and restart it in
  the parent folder `<absolute path of the parent folder>`." Do not continue from here.
- Read `<name>/DESIGN.md`. If it does not say `Status: approved`, **stop** and say:
  "The design is not approved yet. Please finish project-design first (Pi
  `/skill:project-design <name>`, opencode `/project-design <name>`)."
- Read `<name>/OVERVIEW.md` if it exists, and determine the stage (see above). Tell the
  user in one sentence.

## Ground rule: you decide nothing the design leaves open
All behaviour you write into a plan must be in the design. For software these are e.g.
edge cases, error cases, output formats and naming conventions. If such a decision is
missing, **do not make it yourself**:
- For a small gap: ask the user, one question per message, with a recommendation.
  Write the answer into `OVERVIEW.md` under "Decisions" right away and name it in your
  closing message.
- For several or fundamental gaps: stop and recommend completing the design in a new
  session (Pi `/skill:project-design <name>`, opencode `/project-design <name>`).
Purely technical details with no visible effect for the user (e.g. names of internal
helper variables, the folder for a check script's actual output) you may decide yourself.

## Step 2 (stage A): Split by these rules
- **One part = one result that can be checked on its own**, e.g. a module with its test,
  a function, or a chapter.
- **Budget per part: reading and writing together at most about 30% of the context
  window** given in `DESIGN.md`. The rest is for the model's thinking (it stays in the
  context during a part), re-reading, check output and debugging. Estimation aid for
  100000 tokens:
  - at most 5 steps per part;
  - at most 4 files created or changed; many similar tiny files (e.g. expected-output
    files) count together as one, but at most 12 of them per part;
  - the plan itself at most about 150 lines;
  - do not read any file over about 200 lines in full; read larger files only in parts
    (`grep -n`, `sed -n 'a,bp'`). This is a reading rule, **not a size limit** for
    files.
  With a larger window, parts may be larger accordingly.
- **Linear:** each part builds only on earlier parts and states its prerequisites.
- **Part 01** creates the content skeleton (e.g. `.gitignore`, folder structure, empty
  main file).
- **The kickoff prompt handles these, not the plan** (phase 3 adds them automatically):
  - create the folder (the start command), check the git identity, `git init`, create
    `planning/` (part 01);
  - store the plan as `planning/part-NN-PLAN.md` and commit it;
  - create and maintain the handover file `planning/HANDOVER-part-NN.md`;
  - final commit and tag `part-NN` at the end.
  Do **not** put these into the plans and do not describe them in `OVERVIEW.md`. In
  checks, do **not** require an exact number of commits or an exact file list of the
  target folder or `planning/`. Instead check specifically that the files your plan
  creates exist (e.g. `test -f counter.py`).
- **The last part** contains the overall acceptance from `DESIGN.md`. For documentation
  also: cross-references, completeness, facts checked against sources.
- Better one part too many than one part too big.

## Step 3 (stage A): Get the split confirmed
Show the split as a table (part, result, prerequisite, acceptance). For software, name for
each part which checks are added and whether they **fail** on the first run (the rule is
implemented in this part) or **pass at once** (the rule is already in an earlier part).
Then ask **one question**: "Does this split work for you?" After that: "Review by the
review model after which parts?" Give a recommendation: for software after the riskiest part and after
the last part; for documentation **proofreading after every part that writes prose**
(check scripts do not find false statements), plus the overall review after the last part.

## Step 4 (stage A): Write OVERVIEW.md
Read `references/OVERVIEW-template.md` and write `<name>/OVERVIEW.md` from it, with
`Planning state: split confirmed`. **Only the template's sections**; add nothing about
later phases (no start commands, no statements about who creates folders or git). Leave
the "Start commands" section as it is in the template.

## Step 5 (stage B): Write the plans
Read `references/PLAN-template.md` and the most recently written plan (for the checks and
files added so far). Write the next plans `<name>/part-NN/PLAN.md` (two-digit NN: 01, 02,
…), **at most three per stage**. Check each plan per step 6, "Per plan", before writing
the next one. Commit each finished plan right away and record it in `OVERVIEW.md`
(`Planning state: plans up to part NN`, after the last plan `all plans written`).

Every step of a plan needs:
- a concrete **action** with exact file paths (relative to the target folder);
- a **check** with a command and the expected result;
- a **commit** with message `part-NN: …`. No commit "only if something changed": the
  ticked boxes and the handover file change in every step.

Kinds of steps:
- **Software:** add the test or check → run it → implement → check passes → commit. For
  every new check the plan states what happens on the first run: "fails" (the rule comes
  in this part) or "passes at once, because the rule was implemented in part NN". **Do
  not predict how** it fails (e.g. "stdout differs" or "crash"); that depends on the
  earlier implementation. The step's check counts only what is expected, e.g.
  `./check.sh | grep -c '^FAIL (a|b)( |$)'` → `2`.
  Where a test makes no sense (e.g. configuration), use a concrete check with command and
  expected output instead.
- **Documentation:** write section → check against sources or reality → commit. The
  plan contains no factual statement that is not under "Requirements from the design":
  no explanations of terms of your own, no numbers, no examples beyond the design.

**Size limits** for files that grow over several parts are calculated, not estimated:
lines of a comparable section × number of sections, plus 20 %. Guide value for
documentation: a section with command block, output block and explanation needs 20–40
lines. A limit that a check exceeds stops the agent, so be generous.

**Check commands:**
- The expected output is the **complete** output of the command (stdout and stderr).
  Whatever should not be compared, the command discards itself. Example:
  `./check.sh >/dev/null; echo "exit $?"` → `exit 0`, not `./check.sh; echo "exit $?"`.
- **Do not call a shell or interpreter directly** (`bash …`, `sh …`, `python -c …`):
  security rules often block such calls. Call the project files themselves
  (`./script.sh`, `./prog.py`).
- Check **presence** with `grep -Fq '<text>' <file> && echo '<text> present'`, not with
  `grep -c … → 1`: a comment with the same text makes the count fail.
- **Count result lines** by kind only: `./check.py | grep -c '^OK '`, never
  `./check.py | wc -l` (that counts `ERROR` lines too and cannot fail).
- **Count characters** with `grep -nP '^.{89,}$' <file>`, not with `awk 'length'`
  (`mawk` counts bytes, an umlaut counts twice).
- **Count files** with `find <folder> -type f -printf '.\n' | wc -l`, not with
  `ls | wc -l` or `find | wc -l`: otherwise a line break in a name counts twice.
- If a command runs over folders without read permission, it reports errors on stderr;
  then put `2>/dev/null` directly on that command.
- Example commands for samples also create the content (`printf 'x\n' > file`, not
  `touch file`).
- Intermediate files of check scripts live in the project (e.g. `run/`) and are listed in
  `.gitignore`, never in `/tmp`.

**No finished program code in the plan.** The plan describes *what* the program should
do, not *how*. Allowed are:
- a skeleton: file header, function names with parameters and one sentence each on what
  the function does;
- test cases as input and verbatim expected output (taken from the design);
- check commands with verbatim expected result;
- content that goes into a file exactly as written (e.g. `.gitignore`, an example block
  for the README).
Not allowed: programmed logic (loops, calculations, formatting). Reason: nobody checks
code in a plan, so an error in it passes unchanged into the project. The implementing
agent writes the logic; the tests reveal its mistakes.

**Language:** if the output language has special letters (e.g. German ä, ö, ü, ß), use
them in comments, texts, messages and commit messages, no transliterations like
"geprueft". Check every identifier (check names, file names, headings) one by one: is
every word in the output language and spelled correctly?

Every plan must be **understandable on its own**. The implementing agent knows neither the
design nor the other plans. Required facts from the design (tech stack, limits, language,
verbatim output) therefore belong in the plan; do not refer to sections or tables of the
design.

## Step 6: Self-check
**Per plan (stage B, right after writing it):**
- Does every step have an action, a check with expected result, and a commit?
- Does the part stay within budget (step 2)?
- **Does every check fit the state after exactly this step?** Walk through the steps in
  order in your head. A check must not expect anything a later step builds. Remember
  uncommitted files that show up in `git status`.
- **Can every check fail?** A check that always passes is worthless (e.g.
  `grep -c '^(OK|FAIL) …'`, which counts both outcomes, or `git status` for empty
  folders, which git never shows). Replace it with one that really fires on an error.
- **Does every check pass when the result is correct?** Recalculate the expectation
  against the verbatim target output from the design (without files, e.g. `python3 -c`).
  Apply the rules under "Check commands" (complete output, no `bash …`, `grep -Fq`,
  counting with `-printf`, stderr). Always use `LC_ALL=C sort`.
- **Does every check run in the right state?** If a check needs a special state (e.g.
  removed permissions), it creates that state itself and restores it afterwards, all in
  one check. Example:
  `chmod 000 samples/x; ./prog.py samples/x; echo "exit $?"; chmod 755 samples/x`.
  Never require a result and a state that exclude each other.
- **Are the descriptions right?** Recount statements like "3 files" or "24 expected-output
  files" against the commands in the plan (files, folders and links separately; e.g.
  three expected-output files per check).
- **Verbatim output** compared character by character with the design, no placeholders
  like `<N>` instead of the value.
- **Is every factual statement of the plan verbatim under "Requirements from the
  design"?** Otherwise delete it or add it from the design.
- **Does every searched string match the block in the plan?** Look for the text of every
  check (e.g. from `grep -Fq '<text>'`) with `grep -F` in the verbatim block of the same
  plan. If it is missing there, the check always fails: fix it, do not report it as
  "checked".
- **Open outputs:** if the design does not give an output verbatim, write nothing of your
  own but "comes from the real call", add it under "Decisions" in `OVERVIEW.md` and name
  it in the closing message so that the review model checks it.
- **Is there finished program code in the plan?** Replace it with a description and
  test cases.
- Does the plan contain tasks of the kickoff prompt (`git init`, tag, handover file) or
  exact commit counts? Then remove them.

**Across all plans (stage C):**
- Do all parts together cover every item of goal and acceptance in the design?
- Assign every row of the design's edge-case and rule tables to exactly one plan and
  list them. If a row is missing in all plans, add it to the fitting plan.
- Do file and function names match across parts?
- Do the cumulative numbers match (e.g. number of checks and samples after each part)?
- Does every "passes at once, because … in part NN" match what part NN actually
  implements?
- Did you fix any behaviour that is not in the design? Then ask (see ground rule).
- Afterwards set `Planning state: checked` in `OVERVIEW.md`.

Briefly tell the user the result of the self-check.

## Step 7: Commit and finish each stage
`git add <name>/ && git commit -m "<name>: <stage A: split | stage B: plans NN–MM | stage C: plans checked>"`
No tag. Before replying, read `git log --oneline -5` and `<name>/OVERVIEW.md` (line
`Planning state:`) again, even if you think you remember, and name only what is there.
Reply (absolute path from `pwd` for `<planning root>`):
- after stage A or B:
  > Stage <A/B> complete (<what was written>). Next step: start a **new session** in
  > `<planning root>` and repeat **the same command**: in Pi `/skill:project-split <name>`,
  > in opencode `/project-split <name>`.
- after stage C:
  > Phase 2 complete: <number> parts. Next step: start a **new session** in
  > `<planning root>` and run: in Pi `/skill:project-kickoff <name>`, in opencode
  > `/project-kickoff <name>`.
Do not describe later phases in your own words and do not name any commands or next
steps other than those of the template.

## Do not
- **Never rephrase or work around** a block by a security rule (e.g. another command,
  another path, a detour via `cd`). Stop, tell the user about **every** attempt
  (including the blocked ones) and ask them.
- Search for program names (`bash`, `sh`, `pi`, `opencode`), not even as text in a `grep`
  pattern (e.g. to check plans for forbidden calls): security rules block that like a
  call. The review model or the user does this search.
- Create or change anything outside `<name>/`, not even for trying things out or in
  `/tmp`; do not create the target folder.
- Write or run programs to test the plan.
- Change `DESIGN.md`. If something in it is wrong or unclear, tell the user.
- Make decisions the design leaves open (see ground rule).
- Continue with the next stage within a stage; continue with phase 3.

---
Based on "writing-plans" from obra/superpowers (MIT, Jesse Vincent), adapted for local
models with limited context. See the skill repository's NOTICE.md.
