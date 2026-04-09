# Documentation Workflow

This file defines the schema for documentation workflow preferences in the User Development Profile and Project Collaboration Overlay, and the conventions for how the `code-handoff` skill generates and places its own artifacts.

---

## User Development Profile: Documentation Workflow Fields

These are long-term cross-project documentation preferences recorded in the User Development Profile.

| Field | Description |
|---|---|
| `patch_vs_new` | Whether the user tends to patch existing documentation vs create new documents |
| `naming_convention` | Preferred file naming style (kebab-case, snake_case, PascalCase, etc.) |
| `filename_language` | Language used in file names (English / same as code / follow repo convention) |
| `body_language` | Primary language for document body content |
| `use_timestamps` | Whether documents get timestamps by default |
| `timestamp_timezone` | Preferred timezone for timestamps (e.g., `UTC`, `Asia/Shanghai`, `America/Los_Angeles`) |
| `default_doc_directory` | Default directory for permanent documentation |
| `temp_doc_directory` | Default directory for temporary or in-progress documentation |
| `update_index_on_add` | Whether to update an index file when adding new documents |

---

## Project Collaboration Overlay: Documentation Strategy

These are project-specific overrides of the user's documentation workflow preferences.

| Field | Description |
|---|---|
| `project_patch_preference` | Whether this project specifically requires patching existing docs over creating new ones |
| `project_naming_convention` | Project-specific naming convention (if different from user default) |
| `project_doc_directory` | Project's canonical documentation directory |
| `project_index_requirement` | Whether this project requires index file updates |

---

## Skill-Generated Artifact Placement

The `code-handoff` skill generates its own artifacts (handoff packages, intake checkpoints, context exports). The following are the default locations for skill-generated documents.

### Handoff Package

- Default location: wherever the user specifies, or `<project_root>/doc/handoff/` as a fallback
- If the project has an existing documentation structure, place within it following project conventions

### Intake Checkpoint

- Canonical location: `<project_root>/.claude/handoff/pending.md`
- Fallback: same directory as the handoff package

### Context Export (JSON)

- Default location: same directory as the handoff package
- Filename: `context-export.json`

### User Development Profile

- Primary source: user-local path (not in project repo by default)
- See `references/user-development-profile.md` for canonical locations

### Project Collaboration Overlay

- Primary: `<project_root>/.claude/handoff/overlay.md`
- Fallback order: see `references/project-collaboration-overlay.md`

---

## When to Create New Documents vs Patch Existing Ones

Follow this decision sequence when deciding whether to patch or create:

1. **Check user preference:** Does the User Development Profile specify `patch_vs_new`?
2. **Check project overlay:** Does the Project Collaboration Overlay specify a documentation strategy?
3. **Check project conventions:** Does the project repo have an established pattern (e.g., changelogs, ADRs, wikis)?
4. **Apply:** Use the highest-priority applicable rule; if none, default to patching existing documents when the scope is limited, and creating new ones for new topics.

---

## Document Lifecycle for Handoff Artifacts

| Artifact | Lifetime | Cleanup policy |
|---|---|---|
| Handoff draft | Persist until explicitly archived | `persist` |
| Gap report | Persist; update status as gaps resolve | `persist` |
| Validation checklist | Persist; mark items verified/resolved | `persist` |
| Pitfalls & lessons | Persist indefinitely; valuable for future handoffs | `persist` |
| Intake checkpoint (`pending.md`) | Ephemeral; delete after intake completes | `cleanup-on-complete` |
| Context export JSON | On-demand; regenerate as needed | `ephemeral` or `persist` based on user preference |

---

## Language Conventions for Skill-Generated Documents

- All skill-internal documents (workflow rules, reference files, templates) → English
- Skill-generated handoff packages → follow user's language (from `Language Context`)
- Code identifiers, paths, commands → always keep in original form
- If document body language and filename language conflict → prefer body language convention for the body; apply user/project filename convention to the filename
