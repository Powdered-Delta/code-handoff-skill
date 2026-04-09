# Intake Workflow

This file defines the complete intake loop for `handoff-intake`, including session guardrails, bootstrap modes, and the non-plan-host policy.

---

## Session Initialization Guardrails

These are fixed pre-checks executed at the start of every intake session, before any exploration. They are not long-term preferences — they are always executed.

### Step 1: Workspace Cleanliness Check

- Inspect working tree for uncommitted changes
- If dirty **only** because of known local AI sidecar files (see `references/artifact-placement-vcs-policy.md`): treat as acceptable local artifact state; skip commit/stash prompt
- If dirty for any other reason: suggest user first:
  - `commit` changes
  - or `stash` changes
  - or explicitly state their intent to keep the dirty state

### Step 2: Intake Checkpoint Check

- Check for existence of `<project_root>/.claude/handoff/pending.md`
- If found: offer to resume the interrupted intake before starting over
- On resume: do not re-ask confirmed preferences; prioritize unresolved high-impact gaps

### Step 3: Branch Check

- Confirm current branch is the intended working branch
- Flag if HEAD is detached or branch name seems unexpected

### Step 4: Repo Boundary Check

- Confirm current working directory and repo root are what the user intends
- For monorepos: confirm which package(s) are in scope

### Step 5: Minimum Runnable Command Check

- Confirm at least one minimum runnable command exists and is documented
- Ideally validate one command actually runs (mark as `command validated`)

---

## Intake Loop

The core intake pattern is:

```
explore (non-destructively)
  → find high-impact gap?
    → yes: ask user immediately
    → no: continue exploring
  → user answers → continue to next exploration round
  → cannot answer → generate ready-to-forward escalation prompt
→ gaps converge
→ output formal intake plan or intake package
```

### Rules

1. Exploration is always non-destructive first (read files, search code, check toolchain)
2. Any high-impact gap found must trigger an immediate question — never defer
3. User answers before continuing to the next exploration round
4. Critical questions must not be accumulated and asked all at once at the end
5. If the user cannot answer a gap, generate a ready-to-forward prompt targeting the handoff author (see `references/prompt-templates.md`)
6. Gaps converge before outputting a formal intake plan or package

---

## Bootstrap Mode: Cold-Start Bootstrap

**Trigger:** No historical User Development Profile AND no observable collaborative history.

**Rules:**
- Do not run a full questionnaire
- Ask only the minimum high-impact preference set (in this order):
  1. Language preference (handoff output language / communication language) — first, because it affects all subsequent output
  2. Change strategy (modify existing vs add new; minimal change vs structure-first)
  3. Build / test strategy (default build after change; default test after change)
  4. Step-by-step confirmation preference
  5. Commit language and style
  6. Documentation workflow strategy
  7. Whether to avoid touching code other developers are actively working on
  8. Whether to use branches / worktrees

- Mark all other preference fields as:
  - `unknown` — never observed or stated
  - `deferred` — can be filled later
  - `safe default applied` — using a safe assumption that will be listed

---

## Bootstrap Mode: Overlay Initialization

**Trigger:** User Development Profile exists, but new project has no Project Collaboration Overlay yet.

**Rules:**
- Do not re-run cold-start bootstrap
- Process profile preferences by stale_risk:
  - `low` → adopt directly, no re-confirmation needed
  - `medium` → list as `Needs Confirmation`; do not block intake; confirm before relevant decision points arise
  - `high` → queue for immediate confirmation early in intake
- Ask only about project-specific exceptions to the existing profile
- Generate the initial Project Collaboration Overlay based on confirmed exceptions

**Key distinction:** A new project without an overlay is the normal case. It does not equal cold-start. Mixed stale_risk profiles are normal — do not require all-low before proceeding.

---

## Non-Plan Host Policy

### handoff-intake (plan-required)

If the host does not support plan mode:

1. Explicitly state the limitation: cannot reliably perform incremental questioning, checkpoint recovery, and phased convergence
2. Recommend switching to a plan-mode-capable host before running intake
3. Enter `fallback-intake` **only if the user explicitly requests it**

**fallback-intake constraints:**
- Must be marked `degraded: true`
- Limited to: read-only exploration, static gap listing, single-round question collection
- Must not claim standard intake was completed
- Must not output "intake complete" — only "degraded intake draft" or "pending intake package"

### handoff-authoring (plan-preferred)

If the host does not support plan mode:
- Auto-degrade to static handoff package generation
- Still produce the four-part handoff package where possible
- Mark fields not confirmed through multi-round exploration
- No user prompt required to degrade — auto-degrade is acceptable for authoring

---

## handoff-authoring Responsibilities

- Generate the Live Project / Session Handoff
- Fill in the Project Collaboration Overlay as completely as possible
- If user habits are known, contribute to or reference the User Development Profile
- Output only the relevant profile summary for the current module (do not embed the full profile)
- One-time completeness is not required

## handoff-intake Responsibilities

- Use the current handoff to take over
- Check whether the live layer is sufficient to begin work
- Identify high-impact gaps and ask the user immediately
- If profile/overlay data seems stale or incorrect, generate correction suggestions

**Allowed but should be restrained:**
- Updating the Project Collaboration Overlay
- Proposing updates to the User Development Profile

**Must not do:**
- Silently overwrite confirmed long-term preferences without explicit user confirmation

---

## Preference Elicitation Strategy

For known or inferable habits:
- List them for the user to review — do not ask question by question
- Label each with source:
  - `Previously Stated` — user has explicitly mentioned this
  - `Observed` — consistently observable across long-term collaboration
  - `Inferred` — inferred from repo documentation or current context

For habits not yet observed in this session:
- List as `Pending Items`
- Do not force answers; only escalate immediately for high-impact items

---

## Escalation to Handoff Author

Only trigger when all of these conditions are simultaneously met:
- The gap is high-impact (blocker or high severity)
- The current user has already been asked
- The current user cannot supply the information
- The repo and documentation cannot reveal it
- Continuing to guess would significantly increase detour risk

When triggering: output a specific, ready-to-forward prompt (see `references/prompt-templates.md`). Do not merely suggest "go ask the handoff author" — produce the actual prompt.
