# Architecture

This document explains how the `code-handoff` repository is structured, which files are part of the runtime skill, and which files exist for human maintainers.

For the full design rationale and the evolving proposal history, see [plan.md](plan.md).

## Goals

`code-handoff` is designed to solve two related but different tasks:

1. Help an outgoing engineer produce a structured handoff package.
2. Help an incoming engineer take over incrementally, asking for high-impact missing information as early as possible.

The repository is intentionally split so that runtime guidance for Codex stays lean, while deeper design rationale stays available for maintainers.

## Repository Layers

The repository has three different documentation layers with different audiences:

| Layer | Audience | Purpose | Typical files |
|---|---|---|---|
| Skill entry | Codex runtime | Define what the skill does and when it should trigger | `skills/code-handoff/SKILL.md` |
| Runtime references | Codex runtime | Hold detailed schemas, rules, and checklists that are loaded only when needed | `skills/code-handoff/references/*.md` |
| Maintainer docs | Humans maintaining the repo | Explain architecture, decisions, examples, and roadmap | `README*`, `docs/*.md` |

This split is deliberate:

- `SKILL.md` should stay focused on operational behavior.
- `references/` should hold reusable execution details.
- `docs/` should capture rationale, trade-offs, and examples without bloating runtime context.

## Runtime Components

### 1. `SKILL.md`

`skills/code-handoff/SKILL.md` is the canonical runtime entry point.

Responsibilities:

- Provide the skill name and trigger description through YAML frontmatter.
- Define the two operating modes: `handoff-authoring` and `handoff-intake`.
- State host capability requirements and degraded-mode behavior.
- Point Codex toward the detailed reference files.

If the skill's scope or trigger behavior changes, start here.

### 2. `references/`

The `skills/code-handoff/references/` directory contains the detailed runtime rules that are too specific or too long to keep in `SKILL.md`.

Examples:

- `core-schema.md` defines the four-part handoff output.
- `intake-workflow.md` defines the intake loop.
- `question-priority.md` defines when to ask immediately versus defer.
- `context-export-schema.md` defines machine-readable export and checkpoint behavior.

If the behavior changes in a specific sub-area, update the corresponding reference file instead of expanding `SKILL.md` unnecessarily.

### 3. `agents/openai.yaml`

`skills/code-handoff/agents/openai.yaml` is the standard UI-facing metadata file.

Responsibilities:

- Expose a human-facing display name.
- Expose a short description.
- Provide a default prompt for launching the skill.

This file should stay small and product-facing.

### 4. `agents/runtime-config.yaml`

`skills/code-handoff/agents/runtime-config.yaml` is maintainer-oriented structured metadata for this repository.

Responsibilities:

- Keep a structured inventory of current assumptions and runtime-related settings.
- Provide a compact place to summarize capabilities, references, conflict priority, and checkpoint policy.
- Help future maintainers update the repo without reverse-engineering everything from prose.

This file is not a replacement for `SKILL.md` frontmatter or `openai.yaml`.

## Core Information Model

The skill uses a three-layer information model instead of treating all handoff knowledge as one document.

| Layer | Purpose | Lifetime | Default owner |
|---|---|---|---|
| User Development Profile | Long-term personal habits and preferences | Cross-project | Individual user |
| Project Collaboration Overlay | Project-specific overrides of those habits | Per project | Shared within project context |
| Live Project / Session Handoff | Current state, commands, risks, next actions | Per session / per handoff | Current handoff run |

This separation exists to avoid mixing:

- stable user habits,
- project-specific exceptions,
- and time-sensitive session state.

Without this split, intake becomes noisy and stale information becomes hard to reason about.

## Operational Modes

### `handoff-authoring`

`handoff-authoring` is used by the outgoing engineer.

Primary responsibilities:

- produce the current handoff package,
- capture as much live context as possible,
- summarize any relevant user or project-level rules that matter to the next engineer.

Plan mode is preferred but not strictly required. When unavailable, authoring can degrade to a static package.

### `handoff-intake`

`handoff-intake` is used by the incoming engineer.

Primary responsibilities:

- perform non-destructive exploration first,
- identify high-impact gaps quickly,
- ask the current user immediately when missing information changes the next decision,
- converge toward a formal intake plan before code changes begin.

Plan mode is required for standard intake. If the host cannot support plan mode, the skill may only continue as a degraded `fallback-intake`.

## Output Architecture

The runtime output is always modeled as a four-part package:

1. `handoff draft`
2. `gap report`
3. `minimum validation checklist`
4. `pitfalls and lessons learned`

The skill may also create auxiliary artifacts:

- `pending.md` for interrupted intake recovery
- `context-export.json` for machine-readable migration or tooling support

The four-part package is the human-facing core. Auxiliary artifacts exist to support continuity and automation, not to replace the main handoff package.

## Source-of-Truth Rules

Different files play different source-of-truth roles:

| Artifact | Primary role |
|---|---|
| `SKILL.md` frontmatter | Trigger metadata |
| `SKILL.md` body | Runtime behavioral overview |
| `references/*.md` | Runtime detailed rules |
| `agents/openai.yaml` | UI metadata |
| `agents/runtime-config.yaml` | Maintainer-oriented structured inventory |
| `docs/plan.md` | Design proposal and rationale history |
| `docs/decisions.md` | Accepted architectural decisions |

When changing behavior, prefer updating the runtime files first and then documenting the rationale in `docs/`.

## Change Strategy For Maintainers

Use this rule of thumb when updating the repo:

- Change `SKILL.md` if the skill trigger or top-level workflow changes.
- Change `references/` if a detailed rule, schema, or checklist changes.
- Change `openai.yaml` if only the UI-facing metadata changes.
- Change `runtime-config.yaml` if the structured maintainer inventory changes.
- Change `docs/plan.md` when exploring or proposing a new direction.
- Add or update an ADR in `docs/decisions.md` once a decision is actually made.

## Documentation-Driven Runtime Sync

This repository uses a documentation-driven synchronization flow rather than editing every layer in arbitrary order.

### Source hierarchy

For change management, the intended hierarchy is:

1. `docs/plan.md`
   - proposal and exploration layer
   - used to shape or revise a direction before it is finalized
2. `docs/decisions.md`
   - accepted decision layer
   - used to record stable rules that future maintainers should follow
3. `SKILL.md` and `references/*.md`
   - executable runtime source of truth
   - actual skill behavior should eventually match this layer
4. `README*`
   - explanatory and onboarding layer
   - describes the current repo state for humans, but should not be treated as the primary runtime source

### Recommended update flow

When behavior or structure changes, prefer this sequence:

1. Update the proposal or decision documents first.
   - If the idea is still being explored, update `docs/plan.md`.
   - If the direction is already accepted, record or update the relevant ADR in `docs/decisions.md`.
2. Have a human or AI read the updated docs and sync the runtime files.
   - Update `skills/code-handoff/SKILL.md`.
   - Update the relevant `skills/code-handoff/references/*.md`.
   - Update `agents/runtime-config.yaml` when the structured inventory also needs to reflect the change.
3. Update explanatory documentation last.
   - Refresh `README.md`, `README.en.md`, examples, and any maintainer-facing notes that depend on the new runtime behavior.
4. Validate the result.
   - Run structure validation.
   - Run a minimal smoke test against authoring and intake prompts.

### Why this flow exists

Without an explicit flow, this repository is prone to one of two failure modes:

- design docs drift ahead of runtime behavior,
- or runtime files change while maintainer docs and README stay stale.

The documentation-driven flow reduces both risks:

- docs define direction,
- runtime files implement direction,
- README communicates the finalized state.

### Practical guidance for AI-assisted maintenance

If an AI is asked to update this repository, the preferred instruction pattern is:

- read the latest `docs/plan.md` and `docs/decisions.md`,
- identify what changed,
- sync the corresponding runtime files in `SKILL.md` and `references/`,
- then list or fix any remaining documentation drift in README or examples.

This ensures the AI treats design docs as inputs and runtime files as implementation targets, rather than editing every layer independently.

## Current Known Gaps

The repository is structurally valid, but still intentionally incomplete in some areas:

- sample handoff fixtures are not yet populated,
- golden regression outputs are not yet defined,
- automation scripts are still placeholders,
- several example docs are still outlines rather than full worked artifacts.

These are implementation gaps, not architecture gaps.
