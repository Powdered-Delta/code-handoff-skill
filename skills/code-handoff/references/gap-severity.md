# Gap Severity — Gap Report Orthogonal Fields and Rules

This file defines the complete field set for each gap report entry and the rules for classifying, prioritizing, and resolving gaps.

---

## Gap Entry Fields (Orthogonal)

Every gap entry must record all of the following fields independently. Do not conflate type, status, severity, and owner into a single field.

### `kind` — Gap Type

| Value | Meaning |
|---|---|
| `missing project facts` | Objective fact layer gap — information exists somewhere but was not captured (e.g., branch name, entry command, repo boundary). Distinct from "pending user": this information *could* be discovered; it just wasn't yet. |
| `missing overlay rules` | Current project collaboration rules are not explicit; this affects execution decisions |
| `missing user preference confirmations` | Historical preference recorded in profile but not confirmed in this session; high-impact cases need immediate clarification |
| `missing project standards` | Project standard (code quality rule, architecture constraint, security rule) not recorded or not discoverable |
| `missing local credentials` | Local credentials, tokens, API keys, or test accounts are missing — see required sub-fields below |
| `missing runtime dependency` | Runtime dependency information is missing (startup order, cross-repo dep, proxy/tunnel, external service availability) |

**Required sub-fields for `missing local credentials`:**

| Sub-field | Description |
|---|---|
| `required_key` | The specific key or credential name |
| `acquisition_channel` | How to obtain it (team vault, email request, self-service portal, etc.) |
| `secure_acquisition_method` | How to retrieve and store it securely |
| `local_placement` | Where to place it locally (e.g., `.env.local`, `~/.config/tool/credentials`) |
| `existence_verified` | Boolean — whether confirmed to exist (not whether the value is known) |

### `status` — Current State

| Value | Meaning |
|---|---|
| `resolved` | Gap has been filled; information is now available |
| `pending user` | Awaiting the current user (incoming engineer) to supply the information |
| `pending handoff author` | Needs to be asked of the outgoing engineer; escalation prompt should be generated |
| `deferred` | Low priority; intentionally deferred to a later intake round or future session |

### `severity` — Impact Level

| Value | Meaning |
|---|---|
| `blocker` | Intake cannot proceed past this point without resolving the gap |
| `high` | High probability of a significant detour if not resolved before the relevant decision point |
| `low` | Would make the package more complete but does not affect execution path |

### `owner` — Responsible Party

Free text identifying who should resolve this gap:
- `current user` (incoming engineer)
- `handoff author` (outgoing engineer)
- `auto-discoverable` (can be found by reading docs or running a read-only command)

### `next_action` — Specific Next Step

Free text: the specific concrete action to take to resolve this gap.

Examples:
- "Run `git log --oneline -20` to find the current active branch"
- "Ask the user: 'Do you have a `.env.local` file? If not, check the team Notion page for the env variable template.'"
- "Generate escalation prompt targeting the handoff author — ask for the test database seed command"

---

## Priority Order for Resolution

When multiple gaps exist, resolve in this order:

1. `severity: blocker` + `status: pending user` — ask immediately, cannot continue without it
2. `severity: blocker` + `status: pending handoff author` — generate escalation prompt immediately
3. `severity: high` + `status: pending user` — ask before the decision point where it matters
4. `severity: high` + `status: auto-discoverable` — discover it before asking the user
5. `severity: high` + `status: pending handoff author` — generate escalation prompt when user cannot answer
6. `severity: low` + any status — list in gap report; do not block intake on these

---

## Gap Report Formatting

Present the gap report as a structured list. Group by severity within each section, or present as a flat list with all five fields per entry. Both formats are acceptable.

**Recommended flat format:**

```
### Gap: Missing dev server entry command

kind:        missing project facts
status:      pending user
severity:    blocker
owner:       current user
next_action: Ask user: "What command starts the development server? (e.g., npm run dev, yarn dev, make serve)"
```

---

## Relationship to Question Priority

Gaps with `severity: blocker` or `severity: high` and `status: pending user` or `status: auto-discoverable` directly drive the **immediate question** requirement defined in `references/question-priority.md`.

Gaps with `severity: low` or `status: deferred` do not trigger immediate questions during intake.

---

## Resolving Gaps

When a gap is resolved:
1. Update `status` to `resolved`
2. Record where the information came from (update `owner` or `next_action` with the resolution source)
3. If the gap resolution revealed a new user preference, record it in the profile or overlay with source label
4. Do not remove resolved gaps from the report — keep them with `status: resolved` for traceability
