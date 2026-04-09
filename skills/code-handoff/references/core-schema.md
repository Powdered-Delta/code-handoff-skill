# Core Schema — Four-Part Handoff Package

This file defines the complete schema for the four-part handoff package produced by `code-handoff`.

---

## Part 1: Handoff Draft

### Snapshot Identity (mandatory fields)

Every handoff package must include these fields:

| Field | Description |
|---|---|
| `generated_at` | Handoff package generation timestamp (ISO 8601) |
| `workspace_root` | Absolute path to workspace root |
| `HEAD_SHA` | Current HEAD commit hash |
| `dirty_summary` | Uncommitted changes summary: `clean` / `N files modified` / etc. |
| `current_branch` | Current branch name |
| `default_remote_branch` | Default remote branch (e.g., `origin/main`) |
| `env_fingerprint` | Key environment info summary: OS, runtime version, key tool versions |

### Handoff Intent & Baseline Status

| Field | Values |
|---|---|
| `intent` | `feature` / `bugfix` / `debugging` / `incident` / `migration` / `release-handoff` |
| `baseline_status` | `working` / `partially working` / `intentionally broken` / `unknown` |

Note: When minimum validation fails, the system must use `baseline_status` to determine whether it is a process failure or expected state. A `baseline_status: intentionally broken` handoff is a valid scenario — validation failure must not be treated as a process error.

### Handoff Scope

| Field | Values / Description |
|---|---|
| `scope_level` | `whole-project` / `module` / `feature` / `bugfix` / `package` (monorepo) |
| `scope_paths` | List of directories or module paths involved (optional for whole-project) |
| `scope_description` | Free text describing what is specifically covered in this handoff |

Note: Scope affects the intake exploration boundary and question density. A whole-project handoff requires comprehensive exploration; a single-bugfix handoff should focus only on the relevant module.

### Repo Topology

- Whether the workspace root is a git repository
- Repo type: `multi-repo` / `monorepo` / `single-repo`
- Which commands must run in which repo

**Monorepo additional fields** (fill only for monorepo):

| Field | Description |
|---|---|
| `involved_packages` | List of packages/workspaces involved in this handoff |
| `inter_package_deps` | Which packages depend on which |
| `shared_code_location` | Location of shared code / public packages |
| `package_build_test_commands` | Per-package build/test commands (if different from root-level) |

### Branch Topology

- Current main branch
- Current working branch
- Other active branches
- Worktree usage
- Local unpushed commits

### Toolchain Health

For each tool, mark one of:
- `installed`
- `path verified`
- `command validated`
- `not validated in this handoff`

### Command Provenance

For each critical command, mark source:
- `from docs`
- `from user`
- `observed working in this session`
- `inferred template`

### Runtime Dependency Map

| Field | Description |
|---|---|
| `startup_order` | Which services/processes must start in which order |
| `cross_repo_deps` | Whether validating a feature requires starting a service in another repo |
| `local_proxies_tunnels` | Whether any proxy, tunnel, or port-forward must remain active |
| `external_service_availability` | Which external dependencies need mock, substitute, or real connection in local dev |

Note: This field is about actual execution order for intake, not just knowing what dependencies exist.

### Current Phase Goal

Free text: what is the current phase trying to achieve.

### Recommended Execution Order

Ordered list of steps for the incoming engineer to follow.

### Preferred Landing Path

| Label | Description |
|---|---|
| `preferred` | Recommended entry point for this phase |
| `allowed alternatives` | Other valid entry points |
| `avoid for this phase` | Paths to avoid and why |

### Collaboration Constraints (Temporary vs Durable)

Explicitly distinguish:
- Temporary workarounds
- Current long-term rules
- Approaches accepted for this sprint/round to keep things moving

### Summaries (inline, not full documents)

- `Project Standards & Conventions Summary` — code quality tools, TypeScript config, style framework, PR rules, architecture constraints, security rules
- `Project Collaboration Overlay Summary` — current project overrides
- `Relevant User Development Profile Summary` — only profile entries relevant to the current module; do not embed the full profile

### Language Context

Must be included as a formal section (not a footnote). See `references/language-context.md` for field definitions.

---

## Part 2: Gap Report

Each gap entry must record the following orthogonal fields:

### `kind` (gap type)

| Value | Meaning |
|---|---|
| `missing project facts` | Objective fact layer gap — information exists but was not captured (e.g., branch name, entry command, repo boundary) |
| `missing overlay rules` | Current project collaboration rules are unclear, affecting execution decisions |
| `missing user preference confirmations` | Historical preference exists but was not confirmed in this session; high-impact cases need immediate clarification |
| `missing project standards` | Project standards not recorded or not discovered |
| `missing local credentials` | Local credentials / tokens / test accounts missing |
| `missing runtime dependency` | Runtime dependency information missing |

**`missing local credentials` required sub-fields:**

| Sub-field | Description |
|---|---|
| `required_key` | The specific key or credential needed |
| `acquisition_channel` | How to obtain it |
| `secure_acquisition_method` | How to securely retrieve/store it |
| `local_placement` | Where to place it locally |
| `existence_verified` | Whether verified to exist |

### `status` (current state)

| Value | Meaning |
|---|---|
| `resolved` | Gap filled |
| `pending user` | Awaiting current user to supply |
| `pending handoff author` | Needs to be asked of the handoff author |
| `deferred` | Low priority, deferred |

### `severity`

| Value | Meaning |
|---|---|
| `blocker` | Blocks further progress |
| `high` | High probability of significant detour if not resolved |
| `low` | Suggested for completeness |

### `owner`

Who is responsible: current user / handoff author / auto-discoverable

### `next_action`

Free text: specific action to take next to resolve this gap.

---

## Part 3: Minimum Validation Checklist

Contents:
- Minimum build / startup steps
- Minimum smoke test
- Items verified in this session
- Items not verified in this session
- Commands confirmed as actually run (corresponds to `Command Provenance: observed working`)
- Commands that are templates only / not actually run
- Behaviors the incoming engineer should verify first in their first pass

---

## Part 4: Pitfalls and Lessons Learned

Each entry uses the uniform structure defined in `references/pitfalls-format.md`.

Categories (all may be present in a single handoff):
- Project-specific pitfalls
- Common pitfalls for this type of project
- Detours caused by incorrect user preference inference
- Detours caused by unclear repo / branch / overlay
