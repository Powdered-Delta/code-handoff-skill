# code-handoff 项目交接包

> 本文件由 `code-handoff` skill 以 `handoff-authoring` 模式生成，同时作为该 skill 的真实使用示例。  
> 输出语言：中文（跟随当前用户语言）；代码标识符、路径、命令保持原文。

---

## Language Context

| 字段 | 值 |
|---|---|
| `user_facing_language` | zh-CN |
| `default_handoff_output_language` | zh-CN |
| `repo_doc_language` | 混合：`docs/plan.md` 中文，skill 运行文件（`SKILL.md`、`references/`）英文 |
| `code_comment_language` | 不适用（纯 Markdown 仓库） |
| `issue_pr_language` | 待定 |
| `escalation_prompt_language` | zh-CN |
| `bilingual_needed` | 否（维护者中英文均可阅读） |

---

## Part 1: Handoff Draft

### Snapshot Identity

| 字段 | 值 |
|---|---|
| `generated_at` | 2026-04-09 |
| `workspace_root` | `<project-root>` |
| `HEAD_SHA` | 无（仓库已初始化，尚未完成初始提交） |
| `dirty_summary` | 35 个文件已 staged，等待首次提交 |
| `current_branch` | `master` |
| `default_remote_branch` | 未配置（无 remote） |
| `env_fingerprint` | Windows 11；无特定 runtime 要求；校验脚本需 Python 3.8+ |

### 交接意图与基线状态

| 字段 | 值 |
|---|---|
| `intent` | `feature`（初始开工，skill 主体结构全量落地） |
| `baseline_status` | `working`（结构完整，可被 Codex / Claude 读取并执行；尚无自动化测试） |

### 交接范围

| 字段 | 值 |
|---|---|
| `scope_level` | `whole-project` |
| `scope_description` | 涵盖 skill 完整结构：入口文件、19 个 runtime reference、agents 配置、全套维护文档 |

### 仓库结构（Repo Topology）

- 类型：`single-repo`
- git 已初始化，无 remote，无已推送提交
- 无子模块

### 分支状态（Branch Topology）

- 当前分支：`master`
- 无远程追踪分支
- 无未推送提交（首次提交尚未执行）
- 无 worktree

### 工具链状态（Toolchain Health）

| 工具 | 状态 | 备注 |
|---|---|---|
| git | `command validated` | 已用于初始化仓库 |
| Python 3.8+ | `not validated in this handoff` | 仅 `quick_validate.py` 需要；脚本为外部工具，不在本仓库中 |

本仓库无构建步骤、无依赖安装、无编译过程。

### 命令来源（Command Provenance）

| 命令 | 来源 | 说明 |
|---|---|---|
| `git init` | `observed working in this session` | 已执行，仓库初始化成功 |
| `git add .` | `observed working in this session` | 35 个文件已 staged |
| `python -X utf8 <skill-creator-scripts-dir>/quick_validate.py skills/code-handoff` | `from docs` | 来自 README；脚本为外部工具，本次未实际运行 |

### 运行时依赖图（Runtime Dependency Map）

无。本仓库是纯文档型 skill 仓库，无服务、无进程、无外部 API 依赖。

### 推荐执行顺序

1. 完成首次 `git commit`（当前 35 个文件已 staged）
2. 配置 git remote，推送到目标平台
3. 将 `skills/code-handoff/` 安装到目标 Codex / Claude 环境（见 README 使用方式）
4. 用 `quick_validate.py` 校验 skill 结构（需 skill-creator 工具链）
5. 在真实项目上触发 `handoff-authoring` 或 `handoff-intake`，补充 `fixtures/sample-handoffs/` 下的示例

### 当前入口（Preferred Landing Path）

| 标签 | 路径 | 说明 |
|---|---|---|
| `preferred` | `skills/code-handoff/SKILL.md` | skill 运行入口；含 frontmatter，AI 宿主从此加载 |
| `allowed` | `docs/architecture.md` | 理解仓库分层结构的起点 |
| `allowed` | `docs/for-ai-maintainers.md` | AI 维护者的操作手册 |
| `avoid` | `docs/plan.md` | 设计草案，含大量演化历史，不适合作为 runtime 参考 |

### 协作约束（Collaboration Constraints）

**当前长期规则：**

- Skill 本体（`SKILL.md`、`references/`）统一用英文编写
- 维护顺序：`docs/plan.md` → `docs/decisions.md` → `SKILL.md` + `references/` → `README*`（ADR-007）
- `agents/openai.yaml` 只放 UI 元数据；runtime 配置放 `agents/runtime-config.yaml`（ADR-005）
- 不静默修改 `.gitignore`；AI 产物默认不提交

**尚无约束的领域：**

- 分支策略（当前单分支，待定）
- PR 规范（当前无 remote，待定）

### Project Standards Summary

| 领域 | 规范 |
|---|---|
| 代码质量 | 无 linter/formatter（纯 Markdown；格式由人工或 AI 维护） |
| TypeScript / lint | 不适用 |
| 文档语言 | 维护文档：中英混合；runtime 文件：纯英文 |
| 提交风格 | 待定（首次提交尚未完成） |
| CI/CD | 无（待建立） |

### Relevant User Development Profile Summary

当前 session 未加载用户长期 profile；以下为 session 中观察到的偏好：

| 字段 | 值 | 来源 |
|---|---|---|
| `change_strategy` | 倾向先补文档再落 runtime 文件 | `Observed` |
| `commit_strategy` | 改到满意再统一提交，不急于早提交 | `Observed` |
| `documentation_language` | 中文主 README + 英文同步 | `Previously Stated` |
| `css_methodology` | 不适用（本项目无前端） | — |

---

## Part 2: Gap Report

### `[GAP-001]` 尚无 git remote

```
kind:        missing project facts
status:      pending user
severity:    low
owner:       current user
next_action: 确定目标平台（GitHub / GitLab / 其他），执行 git remote add origin <url>，推送初始提交
```

### `[GAP-002]` quick_validate.py 不在本仓库中

```
kind:        missing local credentials
status:      deferred
severity:    medium
owner:       current user
next_action: 安装 Codex / skill-creator 工具链后可用；
             如需脱离工具链校验，可人工检查 SKILL.md frontmatter 包含 name 和 description 字段
required_key:         quick_validate.py
acquisition_channel:  随 skill-creator 工具链分发
secure_acquisition_method: 正常安装 skill-creator 即可
local_placement:      <skill-creator-install-dir>/scripts/
existence_verified:   false（本次未校验）
```

### `[GAP-003]` fixtures/ 和 tests/ 目录为空

```
kind:        missing project facts
status:      deferred
severity:    low
owner:       current user
next_action: 在真实项目上跑一次 handoff-authoring 和 handoff-intake，
             把产物分别放入 fixtures/sample-handoffs/ 和 tests/golden/
```

### `[GAP-004]` docs/examples/ 为占位符

```
kind:        missing project facts
status:      deferred
severity:    low
owner:       current user
next_action: 用真实项目补充 frontend-example.md / backend-example.md / embedded-example.md
```

### `[GAP-005]` 无 CI/CD 流水线

```
kind:        missing project standards
status:      deferred
severity:    low
owner:       current user
next_action: 视需要建立 GitHub Actions 或同类流水线；当前不阻塞任何开发工作
```

---

## Part 3: Minimum Validation Checklist

### 已验证（observed working in this session）

- [x] `git init` — 仓库成功初始化
- [x] `git add .` — 35 个文件成功 staged
- [x] `SKILL.md` frontmatter 包含 `name` 和 `description` 字段
- [x] `agents/openai.yaml` 仅包含 UI 元数据（`interface` + `policy`）
- [x] `agents/runtime-config.yaml` 包含 runtime 配置清单
- [x] `references/` 目录下恰好 19 个文件，与 `SKILL.md` 导航表一一对应
- [x] `README.md`（中文）与 `README.en.md`（英文）互相链接正确

### 未验证（template / not run in this session）

- [ ] `quick_validate.py` 通过（需 skill-creator 工具链）
- [ ] skill 在 Codex 宿主中被正确发现和加载
- [ ] skill 在 Claude Code 中被正确引用和执行
- [ ] `handoff-authoring` 在真实项目上产出完整四段式
- [ ] `handoff-intake` 在真实项目上正确触发增量问询

### 接手后第一轮应优先验证

1. 完成首次提交，确认 git log 正常
2. 配置 remote 并推送
3. 在目标环境引用 `SKILL.md`，确认宿主能识别 frontmatter
4. 用一个真实小项目跑一次 `handoff-authoring`，检查四段式产物是否符合预期

---

## Part 4: Pitfalls and Lessons Learned

### 项目特有坑

#### `agents/openai.yaml` 初版内容过重

**现象：** 初始版本的 `openai.yaml` 包含了 runtime 配置（references 列表、conflict priority、bootstrap 配置、VCS 策略等），体积达 138 行。  
**根因：** 把"给 AI 宿主读的配置"和"给 UI 展示用的元数据"混在了同一个文件里。  
**正确做法：** 按 ADR-005，`openai.yaml` 只放 UI 元数据（`display_name`、`short_description`、`default_prompt`、`policy`）；runtime 结构化配置移到 `agents/runtime-config.yaml`。  
**误导性信号：** 初版 `openai.yaml` 看上去"信息很全"，但实际上违反了 Agents SDK 对该文件格式的预期，会导致宿主解析失败或忽略大部分字段。  
**后续防呆：** 修改 `openai.yaml` 时检查是否引入了非 UI 字段；runtime 配置变更走 `runtime-config.yaml`。

---

#### README 命名与语言主次两次调整

**现象：** 中英文 README 的命名和主次关系在开发过程中改变了两次：  
1. 最初 `README.md`（英文）+ `README.zh-CN.md`（中文）  
2. 改为 `README.md`（中文）+ `README.zh-CN.md`（英文，错误命名）  
3. 最终 `README.md`（中文主）+ `README.en.md`（英文）

**根因：** 语言主次方向（中文作为默认）在开工后才明确，命名没有跟上。  
**正确做法：** 开工前先定好"哪种语言是默认 README"，再创建文件。  
**误导性信号：** `README.zh-CN.md` 的命名暗示"这是中文版"，但如果中文才是默认，文件名约定就应该反过来。  
**后续防呆：** 新增多语言 README 时，先在 `docs/decisions.md` 记录命名约定再创建文件。

---

#### `README.zh-CN.md` 在 git index 中残留

**现象：** 将 `README.zh-CN.md` 重命名为 `README.md` 后，`git status` 显示 `README.zh-CN.md` 仍在 "Changes to be committed" 里（`new file`），同时在 "Changes not staged" 里显示为 `deleted`。  
**根因：** 用 `mv` 在磁盘上重命名文件不会自动更新 git index。index 里仍有旧文件名的记录，新文件名需要单独 `git add`。  
**正确做法：** 用 `git mv old new` 代替 `mv old new`，或者 `mv` 之后同时执行 `git rm --cached old` + `git add new`。  
**误导性信号：** `git status` 的两段输出（staged 区和 unstaged 区）看上去互相矛盾，容易让人以为 git 状态已经正确。  
**后续防呆：** 重命名文件时优先用 `git mv`。

---

### 同类仓库常见坑

#### 维护文档与 runtime 文件同步滞后

**现象：** runtime 文件（`SKILL.md`、`references/`）已更新，但 `README` 或 `docs/architecture.md` 还在描述旧结构。  
**根因：** 维护时先改了执行层，忘了更新说明层。  
**正确做法：** 遵守 ADR-007 的更新顺序；或者在每次 runtime 变更后，把"需同步 README"加入提交前检查。  
**后续防呆：** `docs/for-ai-maintainers.md` 里有明确的更新顺序说明，维护时先读该文档。

---

#### 把设计草案当 runtime 参考

**现象：** 接手者或 AI 直接阅读 `docs/plan.md` 来理解 skill 行为，但该文件包含大量演化历史和被推翻的方案，导致理解偏差。  
**根因：** `plan.md` 是提案层，不是 runtime 层；两者职责不同。  
**正确做法：** 理解 skill 行为看 `SKILL.md` 和 `references/`；理解设计决策看 `docs/decisions.md`；`plan.md` 只在探索新方向时才需要阅读。  
**后续防呆：** 在 `README` 和 `for-ai-maintainers.md` 里明确标注各文件的用途和阅读时机。
