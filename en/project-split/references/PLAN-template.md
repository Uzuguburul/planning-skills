# Part NN of MM: <title>

Project: <name> · Target folder: <target_folder>
Project type: software | documentation
Goal of this part: <1–2 sentences>
Prerequisite: <"none" or "part NN-1 done: …">
Acceptance of this part: <checkable criterion>

## Context (from the design)
- Tech stack / format: <…>
- Output language: <…>
- Limits: <…>

## Requirements from the design (verbatim)
<Every row of the design's edge-case, rule and acceptance tables that this part
implements, copied character by character. Tables (e.g. samples) are only copied, never
rephrased, shortened or changed.>

## Files
- Create: `<path>` – <purpose>
- Modify: `<path>` – <what>

## New checks
- `<check name>` – on the first run: <fails | passes at once, because the rule was implemented in part NN>
<Documentation: call checks pass at once because the blocks come from the real call; a
self-test of the check script shows that the comparison can fail.>

## Step 1: <title>
- [ ] Action: <concrete, with file path; describe behaviour, no finished code>
- [ ] Check: `<command>` → expected: <complete output; multi-line as a verbatim block>
- [ ] Commit: `part-NN: <short description>`

## Step 2: <title>
- [ ] Action: …
- [ ] Check: `…` → expected: …
- [ ] Commit: `part-NN: …`

## Acceptance of this part
- [ ] <command / check> → expected: <…>
- [ ] <check that this part's files exist, e.g. `test -f <file> && echo ok`>

(Final commit, tag `part-NN` and handover file are handled by the kickoff prompt; do not
list them here.)
