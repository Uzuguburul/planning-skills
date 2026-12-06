# Design: <project title>

Status: in progress | awaiting approval   (approved only after explicit consent)
Project name: <name>
Project type: software | documentation   (exactly one value, no mixed type)
Target folder: <target_folder>
Output language: <e.g. English>
Implemented with: Pi | opencode
Model: <e.g. ISTA-DASLab/Qwen3.8-Flash-Next-GSQ-RCO-GGUF, IQ3_XXS>
Context window: <e.g. 100000> tokens
Created: <YYYY-MM-DD>

## Goal
<2–5 sentences: what should exist and work at the end?>

## Non-goals
- <what is explicitly out of scope>

## Chosen approach
<description of the chosen approach>

### Rejected alternatives
- <alternative> – rejected because <reason>

## Tech stack / format
- Language / format: …
- Libraries / tools: …
- Folder structure (rough): …

## Edge cases

| Case | Desired behaviour |
|---|---|
| <e.g. empty folder> | <e.g. message "no files", exit code 0> |
| <…> | <…> |

## Acceptance ("done" means …)
- [ ] <checkable criterion, e.g. `pytest` passes>
- [ ] <one check per edge case from the table above, one that fails on an error>
- [ ] <…>

Expected output, verbatim (one block per sample, character for character):

```
<exact expected output for sample X>
```

## Limits for the implementing agent
(The first three lines are fixed; they are only added to, never replaced.)
- Works only in the target folder.
- Git is mandatory: commit after every step, tag after every part, no `git push`.
- No installs without asking.
- <further limits>

## Reviews by the review model
- Review model: <a different model from the implementing one, e.g. Claude or another local model>
- After the design: yes | no
- Before part 01 starts: yes | no
- After individual parts: <set per part in OVERVIEW.md>

## Open points
- <anything unresolved about the project itself, otherwise "none"; no notes about the planning process>
