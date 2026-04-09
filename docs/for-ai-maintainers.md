# For AI Maintainers

This document is for AI agents that are asked to maintain the `code-handoff` repository itself.

It is **not** part of the runtime skill behavior definition.  
Runtime behavior is still defined by:

- `skills/code-handoff/SKILL.md`
- `skills/code-handoff/references/*.md`

This file exists to help an AI maintainer understand:

- which files are source-of-truth,
- what order changes should be made in,
- how to avoid repository drift,
- and how to validate updates safely.

## 1. What This Repository Contains

This repository has multiple documentation layers with different roles.

| Layer | Main files | Role |
|---|---|---|
| Proposal / exploration | `docs/plan.md` | Evolving design ideas, open thinking, proposed changes |
| Accepted decisions | `docs/decisions.md` | Stable decisions that maintainers should follow |
| Runtime skill | `skills/code-handoff/SKILL.md` | Top-level executable behavior and skill trigger scope |
| Runtime details | `skills/code-handoff/references/*.md` | Detailed runtime schemas, rules, and workflows |
| UI metadata | `skills/code-handoff/agents/openai.yaml` | UI-facing skill metadata only |
| Maintainer structured config | `skills/code-handoff/agents/runtime-config.yaml` | Structured maintenance inventory |
| Human-facing repo docs | `README*`, `docs/architecture.md`, examples | Explanatory and onboarding material |
| Handoff package | `docs/handoff.md` | Structured four-part handoff for this repository; also serves as a real usage example of the skill |

Do not treat all layers as equivalent.

## 2. Source-of-Truth Hierarchy

When you are asked to update this repository, use the following hierarchy:

1. `docs/plan.md`
   - proposal layer
   - captures what is being explored or changed
2. `docs/decisions.md`
   - accepted-decision layer
   - captures what is already decided
3. `skills/code-handoff/SKILL.md`
   - runtime entry point
4. `skills/code-handoff/references/*.md`
   - runtime detailed source of truth
5. `README*` and other explanatory docs
   - should describe the current state after runtime changes are settled

Important rule:

- `README*` should not be used as the primary source for runtime behavior.
- `docs/plan.md` should not be assumed to already be implemented.
- runtime behavior is only complete once `SKILL.md` and the relevant `references/*.md` are updated.

## 3. Recommended Update Flow

When behavior, schema, or repository structure changes, use this order:

### Step 1: Read proposal and decision context

Read at least:

- `docs/plan.md`
- `docs/decisions.md`

Also read as needed:

- `docs/architecture.md`
- relevant example docs

Your first task is to determine:

- what is still proposal,
- what is already accepted,
- and what runtime files should reflect that state.

### Step 2: Update runtime files

Update the actual runtime layer:

- `skills/code-handoff/SKILL.md`
- relevant files under `skills/code-handoff/references/`

Update `skills/code-handoff/agents/runtime-config.yaml` if the structured inventory should also change.

Only update `skills/code-handoff/agents/openai.yaml` if the UI-facing metadata changes.

### Step 3: Sync explanatory docs

After runtime files are aligned, update:

- `README.md`
- `README.en.md`
- candidate README files if they are still being compared
- `docs/architecture.md`
- examples or maintainer notes when needed

### Step 4: Validate

At minimum, run:

```bash
# Replace <skill-creator-scripts-dir> with the scripts/ directory under your actual installation
python -X utf8 <skill-creator-scripts-dir>/quick_validate.py skills/code-handoff
```

Then do a minimal reasoning-based smoke check:

- does the skill still have valid frontmatter?
- does the description still match the intended trigger scope?
- do the runtime references still match the documented behavior?
- does the README still describe the current structure accurately?

## 4. How To Decide Which File To Edit

Use this mapping:

| If the user wants to change... | Edit first |
|---|---|
| Skill name, trigger scope, top-level workflow | `skills/code-handoff/SKILL.md` |
| Intake rules, schema fields, checkpoint behavior, question logic | `skills/code-handoff/references/*.md` |
| UI display name, short description, default prompt | `skills/code-handoff/agents/openai.yaml` |
| Maintainer-oriented structured inventory | `skills/code-handoff/agents/runtime-config.yaml` |
| Design rationale, proposed architecture, future ideas | `docs/plan.md` |
| Stable accepted decisions | `docs/decisions.md` |
| Human-facing explanation of the current repo | `README*`, `docs/architecture.md` |

If unsure, ask this question:

> Will the runtime behavior of the skill change?

If yes:

- start from `SKILL.md` or `references/`

If no:

- the change is probably documentation-only

## 5. What Not To Do

### Do not treat `README` as runtime truth

The README explains the repository to humans.  
It is not the canonical runtime behavior definition.

### Do not update only `docs/plan.md`

If the user asks for an actual behavior change, updating only the proposal document is incomplete.

You should either:

- also update the runtime files, or
- explicitly say the change is proposal-only

### Do not dump every detail into `SKILL.md`

Keep `SKILL.md` focused on:

- trigger scope,
- top-level runtime behavior,
- mode rules,
- reference navigation

Put detailed schemas and local rules into `references/`.

### Do not use `openai.yaml` as a catch-all config file

`openai.yaml` is for UI-facing metadata.  
If richer structured maintenance information is needed, use:

- `skills/code-handoff/agents/runtime-config.yaml`

### Do not silently drift across layers

Avoid these failure modes:

- `docs/plan.md` changes, but runtime files stay stale
- runtime files change, but `README` still describes the old state
- a decision is treated as accepted, but never recorded in ADR form

## 6. When To Add An ADR

Add or update an ADR in `docs/decisions.md` when a change affects:

- repository structure,
- source-of-truth layering,
- skill operating modes,
- plan-mode requirements,
- profile / overlay / live-session boundaries,
- runtime checkpoint rules,
- long-term maintenance workflow

Do not use ADRs for trivial wording edits or small local clarifications.

## 7. AI Instruction Pattern

If you are acting as the AI maintainer, a good internal workflow is:

1. Read `docs/plan.md` and `docs/decisions.md`.
2. Identify the delta between proposal, accepted decisions, and runtime files.
3. Update `SKILL.md` and relevant references.
4. Update `runtime-config.yaml` if needed.
5. Update README and architecture docs to remove drift.
6. Validate.
7. Report:
   - what changed,
   - what was intentionally left unchanged,
   - and any remaining drift or open questions.

## 8. Minimal Validation Checklist For AI Maintainers

Before finishing, check:

- `SKILL.md` has valid YAML frontmatter.
- `openai.yaml` remains standard UI metadata, not overloaded config.
- new reference files are actually referenced where appropriate.
- file names in README still match the repository.
- any new rule introduced in docs is either:
  - reflected in runtime files, or
  - explicitly marked as proposal-only.

## 9. Practical Summary

When maintaining this repository:

- read design docs first,
- implement changes in runtime files second,
- sync human-facing docs last,
- validate before finishing.

That order is the main rule this file exists to preserve.
