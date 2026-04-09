# Toolchain Health

This file defines how to assess and record toolchain state, and how to label command provenance in the handoff package.

---

## Toolchain Health Status Labels

For each tool or runtime in the handoff, record one of these states:

| Status | Meaning |
|---|---|
| `installed` | The tool exists on the system (found via `which` / `where`, or registry) |
| `path verified` | The tool is on PATH and resolves correctly |
| `command validated` | A specific command using this tool was actually run and produced the expected output in this session |
| `not validated in this handoff` | The tool is assumed to exist but was not verified in this session |

**Use `command validated` only for commands actually run and verified in the current session.** Do not use it speculatively.

---

## Fields per Tool

| Field | Description |
|---|---|
| `tool_name` | Name of the tool (e.g., `node`, `pnpm`, `cargo`, `docker`) |
| `required_version` | Version required by the project (from `.nvmrc`, `package.json engines`, `Cargo.toml`, etc.) |
| `installed_version` | Version actually installed (from `node --version`, `pnpm --version`, etc.) |
| `status` | One of the four status labels above |
| `version_match` | `match` / `mismatch` / `unknown` |
| `notes` | Any relevant notes (e.g., "managed by nvm", "system install", "Docker-only") |

---

## Common Tools to Check

Adjust this list for the project type. Check what is actually required, not a generic list.

**Frontend:**
- `node` — runtime
- `npm` / `pnpm` / `yarn` / `bun` — package manager
- `vite` / `webpack` / `next` / etc. — bundler / framework CLI
- `eslint` — linter
- `tsc` — TypeScript compiler

**Backend:**
- Language runtime (Node.js, Python, Go, Rust, Java, etc.)
- Package manager (npm, pip, cargo, mvn, etc.)
- Database CLI (psql, mysql, redis-cli, etc.)
- Migration tool (prisma, alembic, flyway, etc.)
- Container runtime (docker, podman) — if in use

**Embedded:**
- Cross-compiler toolchain (arm-gcc, LLVM, Keil, etc.)
- Flash programmer CLI (openocd, pyocd, st-flash, etc.)
- Build system (make, cmake, idf.py, etc.)

**Infrastructure:**
- IaC tool (terraform, pulumi, cdk, ansible)
- Cloud CLI (aws, gcloud, az)
- Container runtime (docker, podman)

---

## Command Provenance Labels

For each critical command in the handoff, record its source:

| Label | Meaning |
|---|---|
| `from docs` | Command taken directly from project documentation (README, wiki, runbook) |
| `from user` | Command provided or confirmed by the current user in this session |
| `observed working in this session` | Command was actually run in this session and produced the expected result |
| `inferred template` | Command was inferred from project structure or conventions; not confirmed |

**Use `observed working in this session` only when the command was actually executed and validated.**

Commands labeled `inferred template` must be treated as untested and should appear in the "not verified" section of the Minimum Validation Checklist.

---

## Validation Checklist Integration

The `command validated` toolchain status and `observed working in this session` command provenance directly feed into Part 3 of the handoff package (Minimum Validation Checklist):

- Commands with `observed working in this session` → list under **"Verified in this session"**
- Commands with `from docs` or `inferred template` but not run → list under **"Template / not run in this session"**

---

## Toolchain Version Mismatch Handling

If `version_match: mismatch`:
- Record both required and installed versions
- Note the potential impact (build failure, runtime behavior difference, etc.)
- Add to gap report if the mismatch is likely to block the smoke test or first build
- Suggest version manager usage if appropriate (nvm, pyenv, rbenv, asdf, etc.)

---

## Runtime Dependency Map

Beyond individual tools, the handoff should record the **startup sequence** and cross-service dependencies:

| Field | Description |
|---|---|
| `startup_order` | Which services/processes must start in which sequence |
| `cross_repo_deps` | Whether validating a feature requires a service running in another repo |
| `local_proxies_tunnels` | Whether any proxy, tunnel, or port-forward must remain active during development |
| `external_service_availability` | Which external dependencies require mock, substitute, or real connection in local dev |

This is distinct from "knowing the dependency graph" — it is about the actual execution sequence the incoming engineer must follow.
