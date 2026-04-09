---
name: code-handoff
description: Structured code project handoff and intake for frontend, backend, embedded, data or ML, infrastructure, SDK or library, and mobile projects. Use when Codex needs to create a four-part handoff package for an outgoing engineer, perform a plan-mode intake for an incoming engineer, track high-impact gaps, resume from checkpoint, or carry forward user and project handoff context.
---

# code-handoff

A general-purpose skill for structured code project handoff and intake.

Covers: frontend, backend, embedded, data/big-data, infrastructure, SDK/library, mobile, ML/AI engineering.

## Host Capability Requirements

**Full capability (required for standard intake):**
- File system access (read / write / search)
- Shell command execution
- Plan mode support
- Incremental questioning (multi-turn dialogue)

**Degraded mode (automatic fallback when requirements are unmet):**
- Output static handoff markdown only; no exploration
- Mark output with `degraded: true` and list missing capabilities
- Do not attempt intake loop
- For `handoff-intake`: first recommend switching to a plan-mode-capable host; enter `fallback-intake` only if user explicitly requests it
- For `handoff-authoring`: proceed with static package generation; mark unconfirmed fields explicitly

## Modes

### handoff-authoring

Used by the outgoing engineer.

**Goal:** Produce a structured four-part handoff package reflecting the current project state.

**Behavior:**
- Generate the Live Project / Session Handoff
- Fill in the Project Collaboration Overlay as completely as possible
- If user habits are known, contribute to or reference the User Development Profile
- Output only the relevant profile summary for the current module — do not embed the full profile
- One-time completeness is not required; the package can be iterated

**Plan mode:** preferred. If host does not support plan mode, auto-degrade to static package generation and mark unconfirmed fields.

### handoff-intake

Used by the incoming engineer.

**Goal:** Take over an existing project using a handoff package (or the project itself), converge on high-impact gaps, and produce a formal intake plan before making any changes.

**Behavior:**
1. Execute Session Initialization Guardrails (non-destructive pre-checks)
2. Check for `pending.md` checkpoint; if found, offer to resume rather than restart
3. Explore non-destructively (read files, search code, check toolchain)
4. When a high-impact gap is found, immediately ask the user — do not defer
5. After the user answers, continue to the next exploration round
6. Do not accumulate critical questions to ask all at once at the end
7. If the user cannot answer, generate a ready-to-forward prompt targeting the handoff author
8. After gaps converge, output the formal intake plan or package

**Plan mode:** required. If host does not support plan mode:
- Clearly state the limitation: cannot reliably perform incremental questioning, checkpoint recovery, or phased convergence
- Recommend switching to a plan-mode-capable host
- Enter `fallback-intake` only if user explicitly requests it
- `fallback-intake` must be marked `degraded: true`
- `fallback-intake` is limited to read-only exploration, static gap listing, and single-round question collection; must not claim standard intake was completed

## Three-Layer Information Model

```
┌─────────────────────────────────────────────────┐
│         User Development Profile                │  long-term, cross-project
│   (habits, preferences, authorization scope)    │  per user, local-default
├─────────────────────────────────────────────────┤
│        Project Collaboration Overlay            │  project-level overrides
│    (exceptions to long-term preferences)        │  per project, explicit
├─────────────────────────────────────────────────┤
│       Live Project / Session Handoff            │  current state
│  (entry points, commands, risks, module goals)  │  per session
└─────────────────────────────────────────────────┘
```

See `references/user-development-profile.md`, `references/project-collaboration-overlay.md`.

## Six-Level Conflict Priority

When any two layers conflict, apply this priority (highest wins):

1. **Platform / Safety Constraints** — hardcoded, never overridden
2. **Project Standards & Conventions** — objective project engineering constraints
3. **Project Collaboration Overlay** — project-level preference exceptions
4. **User Development Profile** — long-term personal preferences
5. **Team Development Profile** — team defaults (multi-user environments)
6. **Current Session Inference** — inferred from current context

**Platform / Safety Constraints (level 1) include:**
- No force-push to protected branches (main / master / release)
- No production data deletion or unconfirmed database migrations
- No secrets / PII in logs, commit messages, or PR bodies
- No irreversible commands (`rm -rf`, `DROP TABLE`, prod deploy) without explicit user confirmation
- Respect host sandbox permissions; do not attempt to bypass

**Conflict handling:**
- Explicit conflict (overlay vs profile): use overlay; mark `project-specific override`
- Ambiguous conflict: do not guess; add to gap report as high-impact; ask user immediately
- Profile vs current session: do not modify profile; mark `possible stale preference`; defer to confirmation
- Three-way conflict (overlay / user profile / team profile): overlay wins if applicable; otherwise user profile over team profile; if ambiguous, mark high-impact gap and ask user

## Bootstrap Mode

### Cold-Start Bootstrap

Triggered when: no historical profile AND no observable history.

Rules:
- Do not run a full questionnaire
- Ask only the minimum high-impact preference set
- Mark other fields as `unknown` / `deferred` / `safe default applied`

**Minimum confirmation set (in priority order):**
1. Language preference (handoff output language / communication language)
2. Change strategy preference
3. Build / test strategy
4. Whether step-by-step confirmation is needed
5. Commit language and style
6. Documentation workflow strategy
7. Whether to avoid touching code other developers are actively working on
8. Whether to use branches / worktrees

### Overlay Initialization

Triggered when: profile exists, but new project has no overlay yet.

Rules:
- Do not re-run cold-start bootstrap
- Process profile preferences by stale_risk level:
  - `low` → adopt directly, no re-confirmation needed
  - `medium` → list as `Needs Confirmation`, do not block intake, confirm before relevant decision points
  - `high` → queue for immediate confirmation early in intake
- Ask only about project-specific exceptions to the existing profile
- Generate initial Project Collaboration Overlay

Note: A new project without an overlay is the normal state. It does not equal cold-start. Mixed stale_risk profiles process per level — do not require all-low before proceeding.

## Language Rules

**Skill body:** always English (SKILL.md, references, agents/openai.yaml, prompt templates, workflow rules).

**Handoff package output:** defaults to current user's language.

**Always keep in original form regardless of output language:**
- Code identifiers
- File paths
- Shell commands
- Config keys
- API / schema names
- Environment variable names

**Language mismatch handling:**
- Conversation language: follow current user
- Handoff summary language: follow current user
- Repo-native naming: keep original
- Escalation prompts to handoff author: default one version in current user language; if repo/team primary language differs, append a version in that language

**Language context must be recorded in every handoff package.** See `references/language-context.md`.

## Incremental Questioning Principle

**Ask immediately when any of the following is true:**
- The missing information would block further exploration
- The missing information would change the implementation or validation path
- The missing information determines whether a command can run
- The missing information determines the default entry point
- The missing information affects language or communication approach
- The missing information affects priority, scope, or responsibility boundaries
- The missing information affects repo / branch / worktree selection
- The missing information affects whether the user would accept the current change approach

**Do not ask immediately when:**
- The information can still be discovered through non-destructive exploration
- The information does not block current intake progress
- The information would only make the package more complete but does not affect the next decision

## Preference Elicitation Strategy

For known or inferable habits:
- List them for the user to review; do not ask question by question
- Label each: `Previously Stated` / `Observed` / `Inferred`

For habits not covered in this session:
- List as `Pending Items`
- Do not force answers; only ask immediately for high-impact items

## Profile Ownership Rules

| Layer | Creator / Updater | Restriction |
|---|---|---|
| User Development Profile | `handoff-authoring` creates/supplements; `handoff-intake` may suggest corrections | intake must not silently overwrite confirmed preferences |
| Project Collaboration Overlay | both authoring and intake may update | must record source for each entry |
| Live Project / Session Handoff | both authoring and intake may generate and refresh | no restriction |

## Profile Sharing Policy

Default: `sharing_policy: local-only`
- Do not auto-commit to project repository
- Do not auto-sync via git, cloud storage, or other mechanisms
- Do not auto-pull others' profiles to overwrite local profile

Allowed exceptions:
- `export-on-demand`: user explicitly requests export of `user-development-profile.json` for manual migration
- `repo-copy-allowed`: user explicitly requires repo copy for collaborative sharing; repo copy is tagged as `shared copy`, not as local primary source

On conflict between local profile and repo copy: ask user immediately; do not silently merge.

## Escalation to Handoff Author

Trigger only when all of the following are true:
- The gap is high-impact
- The current user has already been asked
- The current user cannot supply the information
- The repo and documentation cannot reveal it
- Continuing to guess would significantly increase detour risk

Output a ready-to-forward prompt — do not merely suggest "go ask the handoff author".

## Handoff Package Schema

See `references/core-schema.md` for the complete four-part schema.

Summary of four parts:
1. **Handoff Draft** — snapshot identity (mandatory), handoff intent, scope, repo topology, branch topology, toolchain health, command provenance, runtime dependency map, landing path, collaboration constraints, project standards summary, overlay summary, profile summary, language context
2. **Gap Report** — per-gap fields: kind / status / severity / owner / next_action (see `references/gap-severity.md`)
3. **Minimum Validation Checklist** — build/start steps, smoke test, verified commands, unverified commands, first-pass review targets
4. **Pitfalls and Lessons Learned** — per-entry: symptom / root-cause / correct-approach / misleading-signals / prevention (see `references/pitfalls-format.md`)

## Artifact VCS Policy

AI-generated artifacts (handoff packages, plans, memory, sidecar docs, generated configs) require explicit VCS handling.

Rules:
- Do not silently modify `.gitignore` (it is a version-controlled project config)
- Support the "not committed and not added to repo ignore" intermediate state
- Trigger VCS policy confirmation when: about to generate an artifact in the repo, or about to stage/commit — not at intake start
- If workspace is dirty only because of known AI sidecar files, treat as acceptable local artifact state; skip commit/stash prompt

See `references/artifact-placement-vcs-policy.md`.

## Intake Checkpoint

If intake is interrupted (session disconnect, agent switch), support resume from checkpoint.

Canonical location: `<project_root>/.claude/handoff/pending.md`
Fallback: handoff package directory.

On new session start: if `pending.md` is detected, offer to resume before starting over.
On resume: do not re-ask confirmed preferences; prioritize unresolved high-impact gaps.

See `references/context-export-schema.md`.

## Reference Files

| File | Contents |
|---|---|
| `references/core-schema.md` | Four-part handoff package schema |
| `references/language-context.md` | Language rules and context fields |
| `references/project-profiles.md` | Domain-specific checklists (frontend / backend / embedded / data / infra / SDK / ML) |
| `references/intake-workflow.md` | Intake loop, session guardrails, bootstrap modes |
| `references/question-priority.md` | Immediate vs deferred question rules |
| `references/pitfalls-format.md` | Pitfall entry format |
| `references/gap-severity.md` | Gap report orthogonal fields and severity rules |
| `references/prompt-templates.md` | Escalation prompt templates (multi-language) |
| `references/user-development-profile.md` | User profile field schema |
| `references/project-standards-conventions.md` | Project standards schema |
| `references/project-collaboration-overlay.md` | Overlay rules and lifecycle |
| `references/repo-and-branch-topology.md` | Repo / workspace / branch / worktree checks |
| `references/toolchain-health.md` | Toolchain status and command provenance rules |
| `references/documentation-workflow.md` | Doc workflow preferences |
| `references/communication-style-modulators.md` | Communication style factors |
| `references/session-initialization-guardrails.md` | Intake pre-checks |
| `references/artifact-placement-vcs-policy.md` | AI artifact VCS strategy |
| `references/tool-mcp-invocation-preferences.md` | Tool and MCP invocation preference schema |
| `references/context-export-schema.md` | Machine-readable export and checkpoint spec |
