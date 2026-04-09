# Session Initialization Guardrails

This file defines the fixed pre-checks that must be executed at the start of every `handoff-intake` session, before any exploration or questioning begins.

These guardrails are not long-term preferences — they are procedural checks that run every time. They apply regardless of whether a User Development Profile or Project Collaboration Overlay exists.

---

## Guardrail Execution Order

Execute the following checks in order. If a check fails or reveals an actionable state, surface it to the user before continuing to the next check.

### Check 1: Intake Checkpoint (pending.md)

**What to check:** Whether `<project_root>/.claude/handoff/pending.md` exists.

**If found:**
- Inform the user that an interrupted intake session was detected
- Offer to resume from the checkpoint rather than starting over
- On resume: do not re-ask confirmed preferences; prioritize unresolved high-impact gaps

**If not found:**
- Continue to Check 2

### Check 2: Workspace Cleanliness

**What to check:** Whether the working tree has uncommitted changes (`git status --short`).

**If dirty only due to known AI sidecar files:**
- Identify whether all dirty files are known AI-generated local artifacts (handoff packages, plans, memory files — see `references/artifact-placement-vcs-policy.md`)
- If yes: treat as acceptable local artifact state; do not prompt for commit/stash
- Continue to Check 3

**If dirty due to other changes:**
- Inform the user of the dirty state
- Suggest the user choose one of:
  - `git commit` — commit the current changes before intake
  - `git stash` — stash and restore after intake
  - Explicitly state intent to keep the dirty state (note this in the intake package)
- Do not proceed with intake until the user responds

### Check 3: Branch Verification

**What to check:** Current branch name and whether it matches the expected working branch.

**If branch matches expectation:**
- Continue to Check 4

**If branch is unexpected:**
- Report the current branch name
- Ask the user to confirm whether this is the correct branch for intake
- If HEAD is detached: flag explicitly — detached HEAD state may cause unexpected behavior with commits

### Check 4: Repo Boundary

**What to check:** That the current working directory and git root are what the user intends.

**For single repos:**
- Confirm `git rev-parse --show-toplevel` matches the expected project root

**For monorepos:**
- Confirm which package(s) are in scope for this intake session
- Confirm where to run package-level vs root-level commands

**For multi-repo:**
- Confirm all required repos are cloned and accessible
- Identify which repo to start exploration in

### Check 5: Minimum Runnable Command

**What to check:** Whether at least one minimum runnable command is documented and ideally validated.

**If a validated entry command exists:**
- Run it (or the cheapest available read-only equivalent) to confirm the environment is functional
- Mark as `command validated` in Toolchain Health

**If no validated entry command exists:**
- Add to gap report as `missing project facts`, `severity: high`
- Ask the user for the entry command before proceeding to exploration

---

## What Guardrails Are NOT

Guardrails are not:
- A questionnaire — they do not ask about user preferences
- A replacement for Bootstrap Mode — Bootstrap Mode handles the case of no profile; guardrails run regardless
- Long-term configuration — they run every session, not just once

---

## Recording Guardrail Results

After all five checks complete, record in the intake package:
- Workspace state: `clean` / `dirty-ai-sidecar-only` / `dirty-kept-by-user`
- Branch: confirmed / flagged
- Repo boundary: confirmed / flagged
- Entry command: `validated` / `documented-not-run` / `missing`

These become part of the Handoff Draft's Snapshot Identity and Toolchain Health sections.

---

## Cross-Reference

- For AI sidecar file identification: see `references/artifact-placement-vcs-policy.md`
- For intake checkpoint resume logic: see `references/context-export-schema.md`
- For entry command validation: see `references/toolchain-health.md`
