You are implementing part <NN> of <MM> of the project "<project title>".

- Working folder: <target_folder> (work only here: write nothing outside it; read outside
  only what the plan explicitly requires)
- Project type: <software | documentation>
- Language of files and comments: <…>
- Your task is **this part only**. Stop afterwards.

## First

**First of all, before any other command:** run `pwd`. If the result is not exactly
`<target_folder>`, **stop immediately** with the message: "Wrong working folder: (output
of pwd). Please quit and restart with the start command from the overview." Then not a
single further command, not even `cd`. A `cd` before the commands would make the
security rules apply to the wrong folder.

<PART 01 ONLY – insert this block:>
1. (`pwd` see above.)
2. Check `git config user.name` and `git config user.email`. If either is missing:
   stop and ask the user. Do not make anything up.
3. If the folder is not a git repo yet: `git init -b main`.
4. Create the folder `planning/`.
<END PART 01>

<FROM PART 02 ON – insert this block:>
1. (`pwd` see above.)
2. Read `planning/HANDOVER-part-<NN-1>.md`.
3. Check with `git tag` that `part-<NN-1>` exists, and with `git status` that nothing is
   pending. If not: stop and ask.
<END FROM PART 02 ON>

Then (all parts):
- Save the plan below unchanged with write as `planning/part-<NN>-PLAN.md` (no extra
  comparison).
- Create `planning/HANDOVER-part-<NN>.md` with the headings "Done", "Open", "Notable".
- Commit: `part-<NN>: plan stored`.

## Plan

<INSERT THE COMPLETE CONTENT OF part-NN/PLAN.md HERE>

## Working rules

1. Do the steps **in order**. Before each step: `git status --short` must be empty;
   otherwise first make the missing commit of the previous step. Per step: do the
   action → **separately** run the check command verbatim, without appending or
   prepending anything → if it passes, add it under "Done" in
   `planning/HANDOVER-part-<NN>.md` and tick the boxes in `planning/part-<NN>-PLAN.md` →
   then commit with the given message, always including `planning/`
   (`git add <files> planning/`). That way everything is committed after every step.
2. **Save context:** never read large files or long output in full. Use `head`, `tail`,
   `grep`, `sed -n 'a,bp'`; show test output only in shortened form.
3. **The plan only:** build nothing that is not in the plan. Also **no additional checks,
   tests or trial runs** beyond those in the plan, not even read-only ones. Ideas for
   improvements go under "Notable" but are not implemented.
4. **Write files only with the write or edit tool**, never via bash (no `cat <<EOF`, no
   `echo … >`, no script). For short files like the handover file, rewrite them in full
   with write instead of patching them with edit.
5. No `git push`, no installs and no changes outside the working folder without asking.
   No temporary files outside either (no `/tmp`).
6. **After a compaction** (the earlier conversation has been replaced by a summary):
   first read `planning/part-<NN>-PLAN.md` (which boxes are ticked?),
   `planning/HANDOVER-part-<NN>.md` and `git log --oneline -5`, then continue. Do not fill
   in anything from memory.
7. **Commands:** always call the project's scripts and programs directly (`./script.sh`,
   `./prog.py`), never via `bash`, `sh` or `python3 -c`. Run each command on its own and
   without `cd … &&` in front: you are already in the working folder. Run commands one
   after another, never several at once.
<DOCUMENTATION ONLY:>
8. **Only supported statements:** every factual statement in the text is under
   "Requirements from the design" in the plan or is backed by a call. Do not invent
   anything, no sentences about the document itself ("there is deliberately no block
   here"). Paths in commands are relative to the working folder.

## Handover file: verifiable facts only

The next part reads the handover file first. Write only what can be verified:
- per check: command, result (shortened) and exit code, e.g.
  "`python3 -m unittest` → `OK (5 tests)`, exit 0";
- no self-assessment like "everything implemented cleanly";
- statements by the user only **quoted verbatim**, never summarised (not: "user
  approved", but: user: "Record the mistake.");
- after a block, **every** attempt, including the blocked ones.

## Stop conditions

Stop and ask the user if:
- a check still fails after **2 attempts**;
- the plan does not match reality (file missing, command does not exist, …);
- something irreversible or security-relevant would be needed;
- a security rule blocks a command. **Never** rephrase it or work around the block (no
  other command, no other path, no detour via `cd`).

Before stopping, write the exact state to the handover file (under "Open": what is
blocking, which commands you tried, with their result) and commit it. Tell the user about
every attempt, including the blocked ones.

## End of part

1. Run the "Acceptance of this part" from the plan.
   <LAST PART ONLY: also the overall acceptance from the design:>
   <criteria from DESIGN.md, section "Acceptance", written out, no reference to DESIGN.md>
2. Finish the handover file (verifiable facts only, see above): what is done, what the
   next part needs to know (file names, interfaces, particulars)?
3. Commit `part-<NN>: done` and tag: `git tag part-<NN>`. Commit nothing after that.
   If the user asks for an addition afterwards: commit, then move the tag to this commit
   with `git tag -f part-<NN>`.
4. Report the result briefly to the user and **stop**. Do not start the next part.
