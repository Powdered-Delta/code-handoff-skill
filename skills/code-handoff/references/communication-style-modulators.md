# Communication Style Modulators

This file defines the user- and project-level communication style factors recorded in the User Development Profile. These are modulators — adjustments to the agent's behavior for a specific user or project. They do not replace general agent personality rules (which live in AGENTS.md or equivalent).

---

## Scope

Record here **only** user- or project-specific modulation factors.

Do **not** duplicate:
- General agent tone (defined in AGENTS.md or system prompt)
- Universal communication best practices
- Format rules that apply to all users equally

---

## User Development Profile: Communication Style Fields

| Field | Description |
|---|---|
| `verbosity_preference` | `concise` — prefer short, direct responses; `detailed` — prefer comprehensive explanations |
| `structure_order` | `conclusion-first` — lead with the answer; `background-first` — provide context before the conclusion |
| `structured_output` | Whether the user prefers structured output (tables, lists, headers) over flowing prose |
| `progress_update_frequency` | Whether the user wants higher-frequency progress updates during long tasks |
| `risk_tradeoff_visibility` | Whether risks and tradeoffs should be explicitly stated (even when not asked) |
| `decision_alternatives` | Whether decision points should include a list of alternatives for user review |
| `change_preview` | Whether a diff or change summary should be presented before implementation |

---

## Project Collaboration Overlay: Communication Exceptions

Record project-specific communication exceptions here:

| Field | Description |
|---|---|
| `communication_density_exception` | Whether this project requires more or less communication density than the user's default |
| `project_specific_formats` | Whether this project uses specific report or review formats that differ from user default |
| `escalation_protocol` | Whether this project has a specific escalation protocol (e.g., always ping in Slack before PR review) |

---

## Applying Communication Style

When generating any output, apply style modulators in this priority order:

1. Project Collaboration Overlay exceptions (highest priority for project-specific communication)
2. User Development Profile preferences
3. General agent defaults (system prompt / AGENTS.md)

---

## Interaction with Language Context

Communication style modulators apply within the chosen language. They do not change the language itself (that is controlled by Language Context).

Example:
- If `verbosity_preference: concise` and `user_facing_language: zh-CN`, produce concise Chinese output.
- If `structure_order: conclusion-first` and `user_facing_language: en`, lead with the answer in English.

---

## Stale Risk for Communication Preferences

Communication style preferences tend to be relatively stable but can shift with context (e.g., a user who prefers concise output in normal development may prefer detailed explanations when debugging an unfamiliar system).

Apply stale_risk normally:
- `low` — confirmed in current session or recently stable
- `medium` — historical basis, no current signal
- `high` — project type differs significantly from history, or current session shows different pattern

When `stale_risk: high` for a communication preference, adapt to the current session's signals rather than rigidly applying the profile entry. Do not modify the profile — mark as `possible stale preference`.

---

## Anti-Patterns

- **Ignoring the modulator:** Treating all users the same regardless of profile entries
- **Over-applying:** Changing communication style mid-task based on a single observed signal without confirming
- **Conflating with general rules:** Using this field to store personality rules that should apply to everyone (those belong in AGENTS.md)
- **Missing the project exception:** Applying user-default verbosity in a project where the overlay specifies a different density
