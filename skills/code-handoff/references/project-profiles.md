# Project Profiles — Domain-Specific Checklists

Each domain section lists the additional fields required beyond the common handoff schema (`references/core-schema.md`). Include only the sections relevant to the current project type. Multiple sections may apply (e.g., a frontend + backend monorepo).

---

## Frontend

Additional fields for the Handoff Draft:

| Field | Description |
|---|---|
| `node_version` | Node.js version (check `.nvmrc`, `.node-version`, or `package.json engines`) |
| `package_manager` | npm / yarn / pnpm / bun — and version |
| `dev_server_command` | How to start the development server |
| `dev_server_port` | Default dev server port |
| `env_injection_method` | How environment variables are injected (`.env`, shell export, build-time config) |
| `env_files` | Which `.env` files are in use (`.env.local`, `.env.development`, etc.) |
| `mock_api_setup` | How mock APIs are configured (MSW, json-server, fixture files, proxy) |
| `browser_compatibility_targets` | Target browsers and versions |
| `typescript_strict_config` | Whether `strict` mode is enabled; which strict options are disabled |
| `css_framework` | Tailwind / UnoCSS / CSS Modules / styled-components / SCSS / inline / native `<style>` |
| `css_methodology_notes` | Mixed-use policy; utility-first restrictions; CSS-in-JS policy |
| `lint_rules_and_config` | ESLint config location; which rules are errors vs warnings; CI enforcement |
| `bundler` | Vite / webpack / esbuild / Turbopack — and relevant config |
| `ssr_ssg` | Whether SSR / SSG is in use and which framework (Next.js, Nuxt, Astro, etc.) |
| `component_library` | Component library in use (if any) and versioning notes |
| `state_management` | State management approach (Redux, Zustand, Jotai, Context, etc.) |

Additional gap categories to check:
- Missing env file or env variable documentation
- Missing mock API configuration
- Missing dev server start command (must be `command validated`)

---

## Backend

Additional fields for the Handoff Draft:

| Field | Description |
|---|---|
| `service_entry` | Main service entry point (file or command) |
| `service_port` | Default port |
| `database_type` | Database engine and version |
| `database_connection` | Connection string location (env file, secret manager, config) |
| `migration_tool` | Migration tool and current migration state |
| `migration_command` | How to run migrations |
| `seed_command` | How to seed test data |
| `message_system` | Message queue / event bus (Kafka, RabbitMQ, etc.) — if in use |
| `cache_system` | Cache layer (Redis, Memcached, etc.) — if in use |
| `health_check_endpoint` | Health check URL or command |
| `api_doc_location` | OpenAPI / Swagger / GraphQL schema location |
| `auth_flow` | Authentication flow overview and token strategy |

Additional gap categories to check:
- Missing database connection or migration state
- Missing message system startup dependency
- Missing test database or seed data method

---

## Data / Big Data

Additional fields for the Handoff Draft:

| Field | Description |
|---|---|
| `scheduler` | Scheduler in use (Airflow, Prefect, Dagster, cron, etc.) |
| `run_window` | When scheduled jobs run (timezone, frequency, dependencies) |
| `target_tables_partitions` | Tables, partitions, or datasets this handoff involves |
| `backfill_method` | How to trigger a historical backfill |
| `data_quality_checks` | Data quality validation process and tooling |
| `data_source_access` | Access credentials / permissions for data sources |
| `pipeline_entry` | Entry point to trigger or inspect the pipeline |
| `output_destinations` | Where pipeline output is written |

Additional gap categories to check:
- Missing run window or scheduling dependency
- Missing backfill procedure
- Missing data source access credentials (use `missing local credentials` gap kind)

---

## Embedded

Additional fields for the Handoff Draft:

| Field | Description |
|---|---|
| `toolchain` | Compiler toolchain (arm-gcc, LLVM, Keil, IAR, etc.) and version |
| `board_target` | Target board / chip and hardware version |
| `flash_method` | How to flash firmware (OpenOCD, J-Link, ST-Link, custom script) |
| `flash_command` | The actual flash command |
| `serial_jtag_config` | Serial port / JTAG configuration |
| `hardware_version` | Hardware revision this firmware targets |
| `peripheral_deps` | External peripherals required for testing |
| `build_command` | Build command (make, cmake, idf.py, etc.) |
| `debug_entry` | How to start a debug session |

Additional gap categories to check:
- Missing board/chip version (firmware may be version-specific)
- Missing flash command or programmer connection details
- Missing peripheral dependencies for smoke test

---

## Infrastructure

Additional fields for the Handoff Draft:

| Field | Description |
|---|---|
| `iac_tool` | IaC tool (Terraform, Pulumi, CDK, Ansible, etc.) and version |
| `state_backend` | State storage location and access method |
| `credentials_method` | How infrastructure credentials are supplied (env vars, IAM roles, vault) |
| `environment_isolation` | How dev / staging / prod are isolated |
| `rollback_entry` | How to roll back a deployment |
| `deployment_command` | How to apply infrastructure changes |
| `plan_command` | How to preview changes before applying |
| `destroy_guard` | What prevents accidental destruction of production resources |

Additional gap categories to check:
- Missing state backend access
- Missing credential method documentation
- Missing rollback procedure

---

## SDK / Library

Additional fields for the Handoff Draft:

| Field | Description |
|---|---|
| `version_strategy` | Versioning scheme (semver, calver, custom) |
| `example_projects` | Location of example projects or integration tests |
| `compatibility_matrix` | Supported runtime / dependency versions |
| `release_process` | How to cut a release (tagging, changelog, publish command) |
| `publish_command` | How to publish to registry (npm, PyPI, Maven, etc.) |
| `breaking_change_policy` | Policy for breaking changes (deprecation period, migration guides) |
| `api_stability_level` | Which APIs are stable vs experimental |

Additional gap categories to check:
- Missing compatibility matrix
- Missing release / publish procedure

---

## ML / AI Engineering

Additional fields for the Handoff Draft:

| Field | Description |
|---|---|
| `model_version` | Model checkpoint or version in use |
| `dataset_version` | Dataset version and access location |
| `training_entry` | How to start a training run |
| `inference_entry` | How to run inference |
| `gpu_driver_requirements` | GPU type, CUDA/ROCm version, driver version |
| `evaluation_script` | How to run model evaluation |
| `baseline_results` | Known baseline metrics (accuracy, latency, etc.) |
| `experiment_tracking` | Experiment tracking tool (MLflow, W&B, Neptune, etc.) and location |
| `data_access_credentials` | How to access training/evaluation datasets |

Additional gap categories to check:
- Missing model / dataset version
- Missing GPU / driver requirements
- Missing baseline results (needed to judge evaluation success)
- Missing data access credentials (use `missing local credentials` gap kind)

---

## Common Cross-Domain Fields

The following apply to all domains and must always be filled:

- workspace / repository structure
- branch and worktree state
- toolchain and versions
- package management / build system
- default startup entry
- local development entry
- test and validation commands
- current phase goal
- recommended execution order
- prohibited or not-recommended approaches
- project standards and conventions (code quality, TypeScript/lint config, style framework, PR process, dependency management, architecture constraints, security rules)
- known fragile areas and technical debt hotspots
- verified / unverified items
- known risks and temporary workarounds
- common failure triage sequence
- language context
