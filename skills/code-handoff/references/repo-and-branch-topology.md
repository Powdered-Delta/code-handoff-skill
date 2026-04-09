# Repo & Branch Topology

This file defines the checks and fields for the repository structure, workspace structure, branch state, and worktree configuration sections of the handoff package.

---

## Repo Topology Fields

### Basic Repo Structure

| Field | Description |
|---|---|
| `workspace_root_is_git_repo` | Boolean — whether the workspace root is itself a git repository |
| `repo_type` | `single-repo` / `monorepo` / `multi-repo` |
| `command_repo_constraints` | Which commands must be run from which directory or repo |

### Monorepo Additional Fields

Fill only when `repo_type: monorepo`.

| Field | Description |
|---|---|
| `involved_packages` | Which packages / workspaces are in scope for this handoff |
| `inter_package_deps` | Dependency graph between involved packages |
| `shared_code_location` | Location of shared utilities / public packages |
| `package_build_test_commands` | Per-package build/test commands if they differ from the root-level |
| `workspace_manager` | Tool managing the monorepo workspaces (npm workspaces, pnpm workspaces, Turborepo, Nx, Bazel, etc.) |
| `root_vs_package_scripts` | Which scripts run from root vs which must run from the package directory |

### Multi-repo Additional Fields

Fill only when `repo_type: multi-repo`.

| Field | Description |
|---|---|
| `repos_in_scope` | List of repos involved in this handoff with their purposes |
| `cross_repo_startup_order` | Whether any repo must be started before another for validation |
| `shared_config_location` | Whether any configuration is shared across repos and where |

---

## Branch Topology Fields

| Field | Description |
|---|---|
| `main_branch` | Name of the main / trunk branch |
| `current_working_branch` | Branch currently checked out |
| `other_active_branches` | List of other branches currently in active development |
| `worktree_usage` | Whether git worktrees are in use; list paths if so |
| `local_unpushed_commits` | Number and summary of local commits not yet pushed to remote |
| `upstream_tracking` | Whether the current branch has a remote tracking branch |
| `branch_protection_rules` | Which branches are protected (cannot be force-pushed, require PR, etc.) |

---

## Worktree Usage Fields

When worktrees are in use, record:

| Field | Description |
|---|---|
| `worktree_paths` | List of all active worktree paths |
| `worktree_branches` | Which branch each worktree is on |
| `worktree_purpose` | What each worktree is being used for |
| `primary_worktree` | Which worktree is the primary one for this handoff |

---

## Checks to Perform During Intake

### Repository Checks

1. Is the workspace root a git repository? (`git status` from workspace root)
2. Is there a `.git` directory or is this a git worktree?
3. Are there submodules? Are they initialized?
4. For monorepos: is the workspace manager installed? (`npm`, `pnpm`, etc.)

### Branch Checks

1. What is the current branch? (`git branch --show-current`)
2. Does the current branch have unpushed commits? (`git log @{u}..HEAD`)
3. Is the working tree clean? (`git status --short`)
4. What is the default remote branch? (`git remote show origin | grep HEAD`)

### Worktree Checks

1. Are worktrees in use? (`git worktree list`)
2. If worktrees exist: which one is the right one to work in for this handoff?
3. Are there stale or locked worktrees?

### Consistency Checks

1. Does the current branch match what the handoff package describes?
2. Does the HEAD SHA match what the handoff package's `Snapshot Identity` records?
3. If HEAD SHA differs: how far is the current state from the handoff snapshot? (`git log --oneline <handoff_sha>..HEAD`)

---

## Common Topology-Related Pitfalls

- Working in the wrong worktree (e.g., a feature branch worktree when the intake is for the main branch)
- Running package-level commands from the monorepo root, or root-level commands from within a package
- Forgetting to check out the correct branch before running the smoke test
- Treating a multi-repo project as a single repo and missing cross-repo startup dependencies
- Cloning only one repo of a multi-repo project and discovering at smoke-test time that a second service is required

These pitfall types should be checked during intake exploration and flagged early if detected.
