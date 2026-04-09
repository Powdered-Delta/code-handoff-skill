# Decision Log

This file records accepted architecture and repository decisions for `code-handoff`.

Guidelines for future updates:

- Add a new ADR when a meaningful design choice is made.
- Do not silently rewrite old ADRs to match the present.
- If a decision changes, add a new ADR and mark the older one as superseded when appropriate.
- Keep proposal history in [plan.md](plan.md); keep accepted decisions here.

## ADR-001: Split Runtime Skill Files From Maintainer Documentation

**Date:** 2026-04-09  
**Status:** accepted

**Context:**  
The repository needs to serve two audiences at the same time:

- Codex at runtime
- humans maintaining the repository over time

Keeping everything in one file would either bloat runtime context or make the repository hard to maintain.

**Decision:**  
Split the repository into:

- `SKILL.md` for the runtime entry point
- `references/` for runtime detailed rules
- `docs/` for maintainer-oriented rationale, architecture notes, and examples

**Consequences:**  
Benefits:

- runtime context stays smaller,
- the repository is easier to evolve,
- design rationale stays accessible without polluting skill execution.

Trade-off:

- maintainers must keep multiple layers consistent.

## ADR-002: Use A Three-Layer Information Model

**Date:** 2026-04-09  
**Status:** accepted

**Context:**  
Project handoff mixes information with very different lifetimes:

- long-term user habits,
- project-specific exceptions,
- current session state.

Treating all of that as one handoff document makes stale data harder to detect and makes ownership blurry.

**Decision:**  
Adopt these three layers:

1. `User Development Profile`
2. `Project Collaboration Overlay`
3. `Live Project / Session Handoff`

**Consequences:**  
Benefits:

- stale information is easier to reason about,
- ownership is clearer,
- project-specific exceptions no longer overwrite personal defaults by accident.

Trade-off:

- the system becomes conceptually more complex than a single Markdown handoff file.

## ADR-003: Support Dual Modes, But Require Plan Mode For Standard Intake

**Date:** 2026-04-09  
**Status:** accepted

**Context:**  
Outgoing and incoming engineers need different workflows.

- Authoring is mostly about capturing and structuring known state.
- Intake is about discovery, incremental questioning, and deciding when missing information blocks progress.

The intake side is much more sensitive to conversation flow and interruption handling.

**Decision:**  
Support two runtime modes:

- `handoff-authoring`
- `handoff-intake`

Require plan mode for standard intake. If plan mode is unavailable, intake may only continue as degraded `fallback-intake`.

**Consequences:**  
Benefits:

- the skill can enforce incremental questioning for takeover,
- degraded behavior is explicit instead of silently pretending to be complete.

Trade-off:

- some hosts can only support authoring or degraded intake.

## ADR-004: Keep User Profile Local-First By Default

**Date:** 2026-04-09  
**Status:** accepted

**Context:**  
The original goal of the skill is to let each developer maintain their own reusable handoff habits and preferences. Project-level collaboration data is a different concern from personal defaults.

**Decision:**  
Make `User Development Profile` local-first by default:

- local file is the primary source,
- do not auto-sync,
- do not auto-commit profile data into project repositories,
- allow export or repo copies only when the user explicitly asks for them.

**Consequences:**  
Benefits:

- lowers accidental leakage of personal preferences into project repos,
- keeps the default mental model simple,
- avoids surprising synchronization behavior.

Trade-off:

- cross-device reuse requires an explicit export or manual migration step.

## ADR-005: Separate Standard UI Metadata From Repository Runtime Inventory

**Date:** 2026-04-09  
**Status:** accepted

**Context:**  
The repository needs two different YAML roles:

- standard skill UI metadata expected by the surrounding skill tooling
- a richer structured config that helps maintainers understand the repository

Trying to make one file serve both jobs led to a non-standard `openai.yaml`.

**Decision:**  
Use:

- `agents/openai.yaml` for standard UI metadata only
- `agents/runtime-config.yaml` for maintainer-oriented structured inventory

**Consequences:**  
Benefits:

- skill tooling compatibility improves,
- maintainers still keep a structured config file,
- responsibilities between files are clearer.

Trade-off:

- configuration now lives in two YAML files instead of one.

## ADR-006: Standardize Intake Checkpoint Naming As `pending.md`

**Date:** 2026-04-09  
**Status:** accepted

**Context:**  
Earlier drafts mixed multiple checkpoint names, which would make resume logic harder to implement and explain.

**Decision:**  
Use a single checkpoint filename:

- `pending.md`

Canonical location:

- `<project_root>/.claude/handoff/pending.md`

**Consequences:**  
Benefits:

- resume behavior becomes easier to document and implement,
- references and examples can align on one filename.

Trade-off:

- older drafts using alternate names need manual cleanup or migration.

## ADR-007: Adopt Documentation-Driven Runtime Synchronization

**Date:** 2026-04-09  
**Status:** accepted

**Context:**  
This repository has multiple documentation layers with different roles:

- proposal and exploration documents,
- accepted decision records,
- runtime skill files,
- human-facing README and examples.

Without an explicit synchronization rule, updates can easily drift:

- `docs/plan.md` changes but runtime files remain stale,
- or runtime files change while README and maintainer docs still describe the old behavior.

**Decision:**  
Adopt a documentation-driven synchronization flow:

1. update proposal or decision documents first,
2. then sync runtime files from those documents,
3. then update README and other explanatory docs last.

More specifically:

- `docs/plan.md` is the proposal layer,
- `docs/decisions.md` is the accepted decision layer,
- `SKILL.md` plus `references/*.md` are the executable runtime source of truth,
- `README*` is explanatory and should be synchronized after runtime changes land.

**Consequences:**  
Benefits:

- change direction is easier to reason about,
- AI-assisted maintenance gets a clear update order,
- README drift and runtime drift become easier to detect.

Trade-off:

- maintainers need to consciously follow a staged update process instead of editing every file opportunistically.
