# Project Standards & Conventions

This file defines the schema for the `Project Standards & Conventions` section of the handoff package. This section records objective project engineering constraints that are independent of any user preference.

---

## Distinction from Other Layers

| Layer | What it records |
|---|---|
| `Project Standards & Conventions` | Objective project constraints — what this project requires, enforces, or prohibits, independent of who works on it |
| `Project Collaboration Overlay` | How this project overrides the individual's long-term preferences |
| `User Development Profile` | The individual's personal long-term habits |

**Key rule:** Project Standards are above the Overlay and User Profile in the six-level conflict priority. A project standard cannot be overridden by personal preference. If a user prefers `any` but the project standard prohibits it, the project standard wins.

Both `User Development Profile` (personal tendency) and `Project Standards` (project rule) may contain overlapping areas (e.g., TypeScript strictness, CSS methodology) — these represent two different things and must not be conflated.

---

## Schema

### 1. Code Quality & Formatting

| Field | Description |
|---|---|
| `linters_formatters` | Tools in use (ESLint, Prettier, Black, golangci-lint, etc.) and their config file locations |
| `auto_fix_policy` | Whether auto-fix is accepted; whether formatting changes may be mixed into feature PRs |
| `pre_commit_hooks` | Whether pre-commit hooks exist; consequence of bypassing them |
| `ci_lint_enforcement` | Whether CI enforces lint pass before merge; warning vs error policy |
| `typescript_strict_config` | Whether `strict` mode is enabled; which specific strict options are disabled |
| `typescript_any_policy` | Whether `any`, `@ts-ignore`, `@ts-expect-error` are permitted; exemption mechanism |
| `css_style_framework` | Project's adopted CSS methodology (Tailwind / UnoCSS / CSS Modules / SCSS / other); mixed-use policy |

### 2. PR & Code Review Standards

| Field | Description |
|---|---|
| `pr_granularity` | Expected PR size (feature boundary, suggested line limit) |
| `merge_strategy` | `squash merge` / `rebase` / `merge commit` |
| `required_reviewers` | How many approvals required; who must approve |
| `draft_pr_convention` | How draft PRs are used in this project |
| `review_comment_convention` | Whether blocking vs non-blocking review comments have explicit markers |

### 3. Dependency Management Rules

| Field | Description |
|---|---|
| `new_dependency_process` | Free to add / needs discussion / needs approval |
| `lock_file_committed` | Whether lock files are committed to the repo |
| `update_strategy` | Manual / automated tooling (Renovate, Dependabot) / periodic batch |
| `prohibited_dependencies` | Prohibited dependency categories or sources |

### 4. Architecture Constraints & Prohibited Patterns

| Field | Description |
|---|---|
| `module_boundaries` | Which layers/packages must not reference each other |
| `prohibited_patterns` | Explicitly forbidden patterns and their reasons |
| `required_abstractions` | Mandatory abstraction layers for accessing specific resources |
| `hard_rules` | "Never do X" rules with reasons |

### 5. Known Fragile Areas / Technical Debt Hotspots

| Field | Description |
|---|---|
| `high_risk_modules` | Modules or files where changes carry high risk |
| `notify_before_change` | Code areas requiring notification or sign-off before touching (with reason) |
| `planned_but_not_done` | Areas planned for refactor but not yet executed (take extra care when touching) |
| `known_workarounds` | Known unavoidable workarounds that must be labeled as such |

### 6. Security & PII Standards

| Field | Description |
|---|---|
| `pii_data_types` | What data counts as PII; prohibited from logs and plaintext transmission |
| `input_validation_entry` | Mandatory input validation entry points (must not be bypassed) |
| `auth_authz_standard` | Canonical authentication / authorization pattern (custom implementations prohibited) |
| `secret_storage_standard` | Where secrets must be stored (not the acquisition channel — that goes in gap report) |
| `prohibited_hardcoded` | Types of values that must never be hardcoded |

### 7. CI/CD Pipeline Standards

| Field | Description |
|---|---|
| `required_ci_checks` | CI checks that must pass before a PR can merge |
| `auto_deploy_trigger` | Conditions and branches that trigger auto-deployment |
| `deployment_pipeline_stages` | dev / staging / prod stages and their gates |
| `manual_deploy_trigger` | How to manually trigger or cancel a deployment |
| `rollback_method` | Rollback procedure and entry point |

### 8. Test Data Management

| Field | Description |
|---|---|
| `test_data_source` | Fixtures / factories / seeds / mocks / recorded playback |
| `test_data_mutability` | Shared dataset (do not modify) vs per-test independent data |
| `test_accounts` | Dedicated test accounts or test-environment-specific datasets |
| `test_data_reset` | How to reset test data |

### 9. Tribal Knowledge

Information not in code or documentation but essential for the incoming engineer:

| Field | Description |
|---|---|
| `architecture_decision_rationale` | Background for important architectural decisions (the "why" that never made it into an ADR) |
| `domain_experts` | Who to contact for specific domains (include contact method or escalation path) |
| `dead_ends` | Paths confirmed as unworkable (prevents the incoming engineer from re-trying them) |
| `common_misconceptions` | Non-technical misunderstandings — wrong mental models that seem right at first glance |

---

## How to Record Project Standards in the Handoff Package

The full Project Standards schema is maintained in this reference file.

In the Handoff Draft, include a **`Project Standards & Conventions Summary`** — a concise section covering:
- Most critical code quality rules (especially TypeScript and lint enforcement level)
- CSS/style framework and mixed-use policy
- PR requirements
- Any architecture constraints or hard prohibitions the incoming engineer will encounter immediately
- Pointers to fragile areas

The full Project Standards details can be linked or appended separately. Do not embed the full schema inline in the Handoff Draft unless the project is small.
