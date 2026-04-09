# code-handoff

[中文](README.md) | **English**

`code-handoff` is a general-purpose skill for structured code project handoff and intake.  
It helps the outgoing engineer produce a structured handoff package, and helps the incoming engineer genuinely take over a project through incremental questioning — covering frontend, backend, embedded, data/ML, infrastructure, SDK/library, and mobile engineering.

The goal is not "yet another handoff template." It is to turn a one-shot document into **a workflow that can be continued, resumed, and confirmed step by step**.

## Why

Most project handoffs do not fail because there is no documentation at all. They stall because high-impact information is missing:

- What is the first command to run
- Where to start and in what order
- Which commands are just templates, and which were actually verified in this session
- Which paths have already been tried and are not worth retrying
- Which habits belong to the user long-term, and which are exceptions for this project
- When missing information should be asked immediately, rather than collected into a list at the end

`code-handoff` structures exactly this content and turns the intake process itself into a workflow.

## Core Approach

The skill uses a three-layer information model:

| Layer | Purpose |
|---|---|
| `User Development Profile` | Long-term cross-project developer habits |
| `Project Collaboration Overlay` | Current project overrides of long-term preferences |
| `Live Project / Session Handoff` | Real-time state of this handoff session |

Default output is a four-part package:

1. `handoff draft`
2. `gap report`
3. `minimum validation checklist`
4. `pitfalls and lessons learned`

They answer:

- What is the current state
- What is still missing
- What is the minimum to validate
- Which pitfalls to avoid

## Two Modes

### `handoff-authoring`

Used by the outgoing engineer. Goal: produce a structured handoff package — entry points, commands, validation approach, risks, and recommended execution order.

### `handoff-intake`

Used by the incoming engineer. Goal: explore non-destructively first, ask the user immediately when a high-impact gap is found, and converge to a formal intake plan before making any changes.

The key difference from a standard handoff:  
It is not just about "writing things clearly." It is about **helping the next person start faster and take fewer wrong turns**.

## Repository Structure

```text
code-handoff/
  README.md                        Chinese README (primary)
  README.en.md                     English README (this file)
  docs/
    plan.md                        Design proposal and evolution history
    architecture.md                Architecture overview
    decisions.md                   Accepted decisions (ADRs)
    for-ai-maintainers.md          Guide for AI maintainers
    examples/                      Example handoff packages
  skills/
    code-handoff/
      SKILL.md                     Skill entry point
      agents/
        openai.yaml                UI metadata
        runtime-config.yaml        Maintainer-oriented structured config
      references/                  Runtime detailed rules
      scripts/                     Future automation scripts
      assets/                      Static assets
  fixtures/
    sample-handoffs/               Future sample handoff packages
  tests/
    golden/                        Future regression golden outputs
```

## Key Files

| File / Directory | Purpose |
|---|---|
| `skills/code-handoff/SKILL.md` | Skill entry point, trigger scope, top-level behavior |
| `skills/code-handoff/references/` | Runtime schemas, workflows, checklists |
| `skills/code-handoff/agents/openai.yaml` | UI-facing display metadata |
| `skills/code-handoff/agents/runtime-config.yaml` | Maintainer-oriented structured inventory |
| `docs/plan.md` | Proposals, exploration, design evolution |
| `docs/decisions.md` | Finalized long-term decisions |
| `docs/architecture.md` | Current structure and layer explanation |
| `docs/for-ai-maintainers.md` | Operating guide for AI agents maintaining this repo |

## Usage

The actual skill lives in `skills/code-handoff/`.

### Setup

**Let the AI fetch and run the skill directly (no installation)**

Works with AI tools that have file system or network access (e.g., Claude Code). No configuration needed — point the AI at the skill and it runs immediately.

From a local copy:

```
Please read skills/code-handoff/SKILL.md and all files under skills/code-handoff/references/,
understand the complete rules of the code-handoff skill, then use it to help me with this project handoff.
```

From the remote repository (AI clones or fetches on its own):

```
Please fetch the code-handoff skill from https://github.com/Powdered-Delta/code-handoff-skill,
read skills/code-handoff/SKILL.md and the references/ directory, then use it to help me with this project handoff.
```

Good for quick trials or environments where modifying project config is inconvenient.

**Claude Code / Claude Desktop**

Copy `skills/code-handoff/` into your project and add a reference in `CLAUDE.md`, or point the AI directly in conversation:

```
Please use the code-handoff skill at skills/code-handoff/SKILL.md to help me with this project handoff.
```

**OpenAI Codex / Agents SDK-compatible hosts**

Copy or symlink the skill into the Codex skills discovery path — it will be registered automatically via the `SKILL.md` frontmatter:

```bash
# Adjust the path to match your actual Codex installation
cp -r skills/code-handoff/ "$CODEX_HOME/skills/"
# or
ln -s "$(pwd)/skills/code-handoff" "$CODEX_HOME/skills/code-handoff"
```

**Other AI tools**

Any host that can read Markdown files works. Point the AI at `skills/code-handoff/SKILL.md`.

### Typical Usage

| Role | Mode | What happens |
|---|---|---|
| Outgoing engineer | `handoff-authoring` | AI reads `SKILL.md`, collects current project state, produces a four-part handoff package |
| Incoming engineer | `handoff-intake` | AI runs in **plan mode** — explores non-destructively, asks immediately when a high-impact gap is found, converges to a formal intake plan |

### Plan Mode Requirements

`handoff-intake` requires plan mode. `handoff-authoring` does not.

**When the host does not support plan mode:**

- **Intake:** The skill notifies the user of the limitation and recommends switching to a plan-mode-capable host. If the user explicitly continues, intake enters `fallback-intake` — static gap listing and single-round question collection only. Output is marked `degraded: true` and does not count as a completed standard intake.
- **Authoring:** Auto-degrades to static package generation. The four-part output is still produced, but fields not confirmed through multi-round exploration are explicitly marked as unverified.

## Maintenance

This repository follows a documentation-first update flow: direction is set in docs first, runtime files are updated next, README is synced last.

Recommended order:

1. Update `docs/plan.md` or `docs/decisions.md` first
2. Sync changes to `SKILL.md` and the relevant `references/` files
3. Update README and other explanatory docs last

When deciding where to start a change:

| What to change | Edit first |
|---|---|
| Skill name, trigger description, top-level workflow | `skills/code-handoff/SKILL.md` |
| Schema, questioning rules, checkpoint, sub-workflow | `skills/code-handoff/references/*.md` |
| UI display name, short description, default prompt | `skills/code-handoff/agents/openai.yaml` |
| Maintainer structured config | `skills/code-handoff/agents/runtime-config.yaml` |
| Design rationale, ADRs, examples | `docs/*.md` |

## Validation

After changes, run the skill validation script to check `SKILL.md` frontmatter and basic structure.

**Script source:** `quick_validate.py` is bundled with the [skill-creator](https://github.com/openai/codex) toolchain and is not included in this repository.

**Requirements:** Python 3.8+, Codex or skill-creator installed.

```bash
# Replace <skill-creator-scripts-dir> with the scripts/ directory under your actual installation
python -X utf8 <skill-creator-scripts-dir>/quick_validate.py skills/code-handoff
```

The script checks that `SKILL.md` has valid frontmatter (`name` / `description`) and that the skill directory structure is well-formed.

## Current Status

The repository currently has:

- Standard skill directory structure
- `SKILL.md` entry point with frontmatter
- A complete set of runtime reference files
- Architecture and decision documentation for maintainers

Remaining work is best understood as items to build on top of a working foundation, not as defects.

## TODO

- Add a complete intake example
- Add real samples to `fixtures/sample-handoffs/`
- Add regression baselines to `tests/golden/`
- Add automation scripts to `scripts/` as needed

## Documentation

- [`docs/plan.md`](./docs/plan.md): Full design document
- [`docs/architecture.md`](./docs/architecture.md): Architecture overview
- [`docs/decisions.md`](./docs/decisions.md): ADRs and key decisions
- [`docs/for-ai-maintainers.md`](./docs/for-ai-maintainers.md): Guide for AI maintainers

## Examples

Contributions welcome — please anonymize any real project data before submitting.

- [`docs/handoff.md`](./docs/handoff.md): This repository's own handoff package, also a real `handoff-authoring` usage example
- [`docs/examples/frontend-example.md`](./docs/examples/frontend-example.md): Frontend project handoff example (placeholder)
- [`docs/examples/backend-example.md`](./docs/examples/backend-example.md): Backend project handoff example (placeholder)
- [`docs/examples/embedded-example.md`](./docs/examples/embedded-example.md): Embedded project handoff example (placeholder)

## In One Line

`code-handoff` is not a collection of handoff templates. It is a general-purpose skill that makes code project handoff structured, queryable, resumable, and continuously actionable.
