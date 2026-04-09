# Pitfalls Format — Lessons Learned Entry Structure

This file defines the uniform structure for all entries in the "Pitfalls and Lessons Learned" section of the handoff package.

---

## Entry Structure

Each pitfall entry must include all of the following fields:

| Field | Description |
|---|---|
| `symptom` | What the engineer observed — the visible manifestation of the problem |
| `root_cause` | The actual underlying cause, not the symptom |
| `correct_approach` | What to do instead — specific and actionable |
| `misleading_signals` | What made the root cause hard to identify (red herrings, misleading error messages, confusing stack traces) |
| `prevention` | How to prevent this pitfall in the future (tooling, process, documentation, guardrails) |

---

## Example Entry

```
### Pitfall: Dev server silently serves stale build artifacts

Symptom:
  Code changes appear to have no effect after editing a component.

Root cause:
  The dev server was not restarted after modifying `vite.config.ts`.
  Vite does not hot-reload its own config file.

Correct approach:
  After modifying vite.config.ts (or any build config file), always restart
  the dev server with `npm run dev`. Changes to src/ files still hot-reload
  without restart.

Misleading signals:
  - The browser console shows no errors
  - The terminal shows "HMR update" messages, suggesting hot-reload is working
  - The change appears to be applied if you look only at the compiled output
    directory (which is not what the dev server serves)

Prevention:
  Add a comment in vite.config.ts: "Changing this file requires dev server restart."
  Consider adding a section to the project README about build config changes.
```

---

## Categories

The Pitfalls section must explicitly categorize each entry under one of:

| Category | Contents |
|---|---|
| `Project-Specific Pitfalls` | Traps unique to this codebase, project setup, or toolchain |
| `Common Pitfalls for This Domain` | Pitfalls typical for this type of project (frontend / backend / embedded / etc.) |
| `Detours from Incorrect User Preference Inference` | Cases where the agent incorrectly inferred user preferences, leading to extra work |
| `Detours from Unclear Repo / Branch / Overlay State` | Cases where unclear project state (wrong branch, missing overlay, ambiguous repo boundary) caused a detour |

Multiple categories may be present in a single handoff. All four categories should be included even if empty (mark as "None observed in this session").

---

## Writing Guidelines

- **Be specific.** "Something went wrong with the build" is not useful. Name the exact command, file, or behavior.
- **Include the misleading signals.** This is what makes a pitfall entry valuable — it explains why the root cause was hard to find, not just what the root cause was.
- **Keep the correct approach actionable.** The incoming engineer should be able to follow it directly without additional context.
- **Prefer examples over abstractions.** A concrete example of the symptom is more useful than a general description.
- **Do not duplicate.** If a pitfall is already well-documented in the project README or official docs, reference that instead of reproducing it. Add a pitfall entry only when the existing documentation is insufficient or hard to find.

---

## When to Add a Pitfall Entry

Add an entry when:
- You (or the outgoing engineer) actually encountered this problem during the current or previous sessions
- The misleading signals would likely cause the incoming engineer to waste time
- The root cause is non-obvious from the code or documentation

Do not add hypothetical pitfalls that neither the outgoing nor incoming engineer has encountered. The section is a record of actual experience, not a general warning list.
