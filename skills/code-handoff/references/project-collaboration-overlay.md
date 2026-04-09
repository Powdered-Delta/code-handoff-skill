# Project Collaboration Overlay

This file defines the schema, lifecycle, and conflict rules for the `Project Collaboration Overlay` — the project-level record of exceptions to the user's long-term preferences.

---

## Purpose

The Project Collaboration Overlay handles the case where:
- The user's long-term preference is A
- But the current project requires B

It records project-specific overrides of the User Development Profile, without modifying the profile itself.

---

## Storage

**Canonical locations (in discovery priority order):**
1. `<project_root>/.claude/handoff/overlay.md` (recommended first choice)
2. `<project_root>/doc/core/collaboration-overlay.md`
3. `## Project Collaboration Overlay` section within the handoff package
4. Project local memory directory's collaboration rules file

The skill searches in this order and uses the first one found. In v1, a separate file is not required, but the content must exist as an explicit section (not embedded silently in unstructured text).

---

## Field Schema

Each overlay entry covers a specific aspect of project-level preference override:

| Field | Description |
|---|---|
| `branch_strategy` | Current project's branching rules (feature branches required? trunk-based? worktree allowed?) |
| `documentation_strategy` | Whether to patch existing docs vs create new; naming conventions for this project |
| `validation_intensity` | Whether stricter or more relaxed validation is expected compared to user default |
| `worktree_policy` | Whether worktrees are allowed or required in this project |
| `doc_patch_preference` | Whether this project specifically prefers patching existing docs over creating new ones |
| `naming_conventions` | Project-specific naming rules that differ from user defaults |
| `communication_density_exception` | Exceptions to the user's default communication density preference |

**Every entry must include:**

| Meta field | Description |
|---|---|
| `source` | `from user` / `from docs` / `inferred` |
| `last_confirmed` | ISO 8601 date |

---

## Conflict Rules

When Overlay and User Profile conflict, the Overlay takes precedence.

| Conflict type | Rule |
|---|---|
| Explicit conflict (overlay clearly contradicts profile) | Use overlay; mark as `project-specific override` in handoff |
| Ambiguous conflict (overlay seems to override but is unclear) | Do not guess; add to gap report as high-impact; ask user immediately |
| Profile vs current session observation | Do not modify profile; mark as `possible stale preference`; add to pending confirmation |

The Overlay is at priority level 3 in the six-level conflict hierarchy:
> platform-safety > project-standards > **project-overlay** > user-profile > team-profile > current-inference

---

## Lifecycle

| Phase | Action |
|---|---|
| Project start | Created during first handoff or intake session for this project |
| During project | Incrementally updated as new project-specific exceptions are discovered |
| Project end | Archived, not deleted |
| New project | Does not inherit the old overlay by default; only the User Development Profile carries over |

---

## Ownership

| Action | Who |
|---|---|
| Create initial overlay | `handoff-authoring` (preferred) or `handoff-intake` |
| Incremental update | Both authoring and intake may update |
| Source recording | Required for every entry |
| Override without confirmation | Never silently override confirmed profile entries |

---

## Relationship to Project Standards

The Project Collaboration Overlay is **not** the same as Project Standards & Conventions.

| | Project Collaboration Overlay | Project Standards & Conventions |
|---|---|---|
| What it records | Exceptions to the user's personal preferences | Objective project engineering constraints |
| Scope | What this user does differently in this project | What anyone working on this project must follow |
| Conflict priority | Level 3 | Level 2 (higher than overlay) |
| Source | User stated, docs, or inferred from project context | Project docs, CI config, linter config, code review rules |

---

## Handling "No Overlay Yet"

A new project without an overlay is the **normal** case. It is not the same as cold-start bootstrap.

When a profile exists but no overlay has been created:
- Enter Overlay Initialization mode (see `references/intake-workflow.md`)
- Do not re-run cold-start bootstrap
- Only ask about project-specific exceptions to the existing profile
- Generate the initial overlay from the confirmed exceptions

Mixed stale_risk profiles (some `low`, some `medium`, some `high`) are normal. Process each by its level; do not require all-`low` before proceeding.
