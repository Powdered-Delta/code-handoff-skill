# Question Priority — Immediate vs Deferred

This file defines when to ask the user immediately during intake, when to defer, and how to avoid over-questioning.

---

## Ask Immediately

A question must be asked during the current exploration round when **any** of the following is true:

| Condition | Example |
|---|---|
| Missing information would block further exploration | Cannot determine which repo to explore without knowing the project structure |
| Missing information would change the implementation or validation path | Whether to use branch A or branch B fundamentally changes what to explore |
| Missing information determines whether a command can run | Missing env file means the dev server cannot start |
| Missing information determines the default entry point | Unclear whether to use `npm run dev` or `yarn dev` or a Docker command |
| Missing information affects language or communication approach | User language not yet confirmed; affects all subsequent output |
| Missing information affects priority, scope, or responsibility boundaries | Unclear which modules are in scope for this handoff |
| Missing information affects repo / branch / worktree selection | Unclear which worktree or branch to work in |
| Missing information affects whether the user would accept the current change approach | User may strongly prefer minimal changes but intake is heading toward a structural refactor |

---

## Do Not Ask Immediately

Defer a question when **all** of the following are true:

| Condition | Meaning |
|---|---|
| Information can still be discovered through non-destructive exploration | Reading docs, checking config files, running read-only commands may answer it |
| Information does not block current intake progress | Intake can proceed to next exploration step without it |
| Information would only make the package more complete but does not affect the next decision | Adding it would be nice but missing it does not cause a wrong fork |

**Do not pre-emptively ask all questions at the start.** Intake is incremental. Questions arise from exploration findings, not from a pre-generated questionnaire.

---

## Escalation to Handoff Author

Only escalate to the handoff author (generate an escalation prompt) when all of the following are simultaneously true:

1. The gap is high-impact (`severity: blocker` or `severity: high`)
2. The current user has already been asked
3. The current user cannot supply the information
4. The repo and documentation cannot reveal it
5. Continuing to guess would significantly increase detour risk

When escalating, produce a specific ready-to-forward prompt (see `references/prompt-templates.md`). Do not merely say "ask the handoff author."

---

## Priority Ordering Within a Round

When multiple gaps are surfaced in the same exploration round, prioritize questions in this order:

1. Language / communication preference (if not yet confirmed)
2. Blockers (`severity: blocker`) — ask before continuing any further exploration
3. High-impact (`severity: high`) — ask before the decision point where they matter
4. `Needs Confirmation` items from stale profile (Overlay Initialization only) — at relevant decision points
5. Low-priority items — list in gap report; do not ask during intake unless the user wants to go through them

---

## Incremental Confirmation Pattern

After asking a high-impact question and receiving an answer:
- Update the gap entry: `status: resolved`
- Record the confirmed preference (if it is a preference) with source `Previously Stated`
- Continue to the next exploration round using the updated information
- Do not re-ask confirmed preferences in later rounds or in subsequent sessions

---

## Anti-Patterns to Avoid

- **Front-loading:** Generating a full questionnaire at the start of intake and asking all questions at once
- **Back-loading:** Accumulating all questions and presenting them only at the end
- **Re-asking:** Asking about already-confirmed preferences from the current session or from the profile
- **Over-deferring:** Never asking about a high-impact gap because it is "not strictly blocking right now" — it will be blocking soon
- **Under-deferring:** Asking about non-blocking items in the middle of an exploration round, interrupting the flow unnecessarily
