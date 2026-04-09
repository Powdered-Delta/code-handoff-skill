# Tool & MCP Invocation Preferences

This file defines the schema for recording how the agent should invoke tools and MCP services — both the preferred method and the authorization level for each category.

---

## Two Parallel Preference Dimensions

Tool and MCP preferences are split into two orthogonal dimensions that must not be conflated:

| Dimension | Question it answers | Where recorded |
|---|---|---|
| **Authorization Scope** | Can the agent perform this operation at all? | User Development Profile (authorization scope section) |
| **Tool Invocation Preferences** | If allowed, what is the preferred method/tool to use? | This schema |

Both dimensions are part of the User Development Profile but are separate fields. A user may authorize an operation (`auto`) but still have a preference for *how* to do it.

---

## Tool Invocation Preferences Schema

Records the preferred method when the agent performs specific categories of operations.

| Operation Category | Description | Example preference values |
|---|---|---|
| `code_search` | How to search for code / symbols | `rg` / `fd` / `code_index` / `LSP` / `MCP_search` |
| `symbol_level_changes` | How to perform symbol-level code modifications | `LSP_operations` / `MCP_refactor` / `text_replacement` |
| `validation` | How to validate changes or run checks | `repo_native_scripts` / `direct_commands` / `CI_trigger` |
| `git_operations` | How to perform git operations | `local_cli` / `github_cli` / `git_mcp` / `platform_mcp` |
| `file_operations` | How to read/write/edit files | `dedicated_tools` (Edit/Write/Read) / `shell_commands` |
| `browser_interaction` | How to interact with browser-based interfaces | `playwright_mcp` / `browser_mcp` / `manual` |
| `issue_pr_management` | How to manage issues and PRs | `github_cli` / `platform_mcp` / `web_ui` |

---

## MCP Invocation Preferences Schema

Records authorization levels and behavioral preferences for each category of MCP service.

### Authorization Levels

For each MCP category, record one of:
- `auto` — agent may invoke without asking
- `confirm` — agent must confirm with user before invoking
- `never` — agent must not invoke this category

### MCP Categories

| Category | Examples | Notes |
|---|---|---|
| `read_only_mcp` | GitHub search, issue/PR view, file read via MCP | Generally safe to use freely |
| `write_capable_mcp` | Create issue, add comment, merge PR, push via MCP | Requires explicit authorization |
| `admin_prod_mcp` | Production dashboards, infra management panels | Should default to `confirm` or `never` |
| `credential_secret_mcp` | Vault readers, secret managers, key providers | `auto` for metadata only; never for secret values by default |

### Additional MCP Fields

| Field | Description |
|---|---|
| `mcp_metadata_vs_value` | Whether the agent may read credential metadata (key names, existence) but not secret values |
| `mcp_scope_confirmation` | Whether the user wants to confirm the specific MCP scope before each invocation |
| `mcp_audit_trail` | Whether MCP invocations should be logged to a session record |

---

## Relationship to Platform / Safety Constraints

Platform / Safety Constraints (level 1 in the conflict hierarchy) take precedence over all tool and MCP preferences.

Regardless of user MCP preferences:
- Never extract secret values via any MCP service and include them in handoff artifacts
- Never invoke destructive admin MCP operations without explicit user confirmation
- Never bypass a sandbox boundary through MCP

MCP preferences operate within the safe zone defined by Platform / Safety Constraints — they cannot override it.

---

## How to Record Tool/MCP Preferences in the Profile

These preferences should be recorded under the User Development Profile. In the handoff package, they appear in the `Relevant User Development Profile Summary` section — only the entries relevant to the current session's tooling context.

Example entry format:

```
tool_invocation:
  code_search: rg    # prefer ripgrep over code index
  git_operations: local_cli    # prefer git CLI over GitHub MCP
  file_operations: dedicated_tools    # prefer Edit/Write/Read over shell

mcp_invocation:
  read_only_mcp: auto
  write_capable_mcp: confirm
  admin_prod_mcp: never
  credential_secret_mcp: confirm (metadata only)
```

---

## When Tool/MCP Preferences Are Unknown

If the user's tool/MCP preferences have not been recorded:
- Do not batch-ask about them at intake start
- When a situation arises where a tool or MCP choice is needed, ask at that decision point
- Record the preference in the session and update the profile after confirmation
- Add to gap report as `missing user preference confirmations` with `severity: low` (unless the choice immediately affects execution path, in which case `severity: high`)
