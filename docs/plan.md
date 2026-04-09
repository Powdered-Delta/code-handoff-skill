# 通用代码项目交接 Skill 方案 v0.8

## Summary

创建一个通用 skill，暂定名为 `code-handoff`，面向代码开发项目的交接与接手，覆盖前端、后端、嵌入式、数据/大数据、基础设施、SDK/库、移动端、ML/AI 工程等。  
它默认以 **计划模式** 工作，并同时覆盖两端：

- `handoff-authoring`
  - 交接方使用
  - 生成结构化交接包
- `handoff-intake`
  - 接手方使用
  - 必须通过本 skill 在计划模式下接手
  - 以"探索一段 -> 发现关键缺口 -> 立即问用户 -> 继续探索"的循环推进

默认产出为四段式交接包：

1. `handoff draft`
2. `gap report`
3. `minimum validation checklist`
4. `pitfalls and lessons learned`

核心设计原则：

- **skill 本体用英文编写**
- **交接包输出语言默认跟随用户语言**
- **交接流程必须记录语言上下文**
- **信息分三层管理：长期 profile / 项目覆盖层 / 实时状态**

---

## Skill Design

### Skill 本体语言

skill 本体统一使用英文，包括：

- `SKILL.md`
- metadata
- references
- prompt templates
- internal workflow rules

原因：

- 可复用性最高
- 触发覆盖更广
- 适用于跨项目、跨团队、跨语言环境
- 后续更容易扩展或共享

### 交接包输出语言

交接包默认使用当前用户语言输出。  
但以下内容始终保持原文：

- 代码标识符
- 路径
- 命令
- 配置键
- API/schema 名称
- 环境变量名

如果出现语言不一致，采用以下默认规则：

- 对话语言：跟随当前用户
- 交接摘要语言：跟随当前用户
- 仓库原生命名：保持原文
- 向交接方追问的 prompt：默认输出一版当前用户语言；若仓库/团队主语言不同，再附一版对应语言

---

## Information Architecture

### 三层信息模型

将交接 skill 的信息正式拆成三层，而不是混成一个 handoff 包：

#### `User Development Profile`

记录用户长期稳定、可跨项目复用的开发习惯。

特点：

- 变化慢
- 可跨项目复用
- 不需要每次 handoff 都重问
- 适合作为长期记忆

#### `Project Collaboration Overlay`

记录当前项目对长期偏好的覆盖项。

用途：处理"用户平时习惯 A，但当前项目例外，需要按 B 做"的情况。

#### `Live Project / Session Handoff`

记录当前项目、当前阶段、当前会话的实时状态。

包含：当前入口、当前命令、当前验证方式、当前优先改动路径、当前风险与模块目标。

---

### 存储与所有权

#### `User Development Profile` 存储

v1 采用 **Markdown 主文件 + 轻量结构化 frontmatter/字段约定**：

- 主文件：`user-development-profile.md`
- 可选导出：`user-development-profile.json`（由 skill 生成，不手工维护）

Canonical location（按发现优先级排序）：

1. `<codex_home>/handoff/user-development-profile.md`
2. `<user_home>/.codex/handoff/user-development-profile.md`
3. 用户显式指定的本地 profile 路径

默认策略：

- `User Development Profile` 以**用户本地文件**为主，不默认放入项目仓库
- skill 不自动创建 repo 内副本，不自动同步到远程
- 若用户明确要求跨设备/跨终端复用，可通过导出/导入机制手动迁移
- 如果当前宿主没有稳定的用户目录约定，应要求用户显式指定 profile 路径，并在当前 session 记录

#### `Project Collaboration Overlay` 存储

Canonical location（按发现优先级排序）：

1. `<project_root>/.claude/handoff/overlay.md`（推荐首选）
2. `<project_root>/doc/core/collaboration-overlay.md`
3. handoff package 内的固定 `## Project Collaboration Overlay` 段落
4. 项目本地 memory 目录下的协作规则文件

查找规则：skill 按上述顺序查找，找到第一个即采用。v1 不强制单独文件，但必须作为显式段落存在。每条覆盖项应记录来源（`from user` / `from docs` / `inferred`）。

#### `Live Project / Session Handoff` 存储

继续沿用 handoff 产物本身（handoff markdown 或 skill 生成的 structured package）。

#### 所有权

| 层 | 创建/更新方 | 限制 |
|---|---|---|
| `User Development Profile` | `handoff-authoring` 创建/补充；`handoff-intake` 可提修正建议 | intake 不应静默重写已确认偏好 |
| `Project Collaboration Overlay` | authoring 和 intake 均可更新 | 必须记录来源 |
| `Live Project / Session Handoff` | authoring/intake 均可生成和刷新 | 无限制 |

---

### 冲突处理规则

优先级（从高到低）：

1. 平台安全约束（Platform / Safety Constraints）
2. `Project Standards & Conventions`（项目客观工程约束）
3. `Project Collaboration Overlay`（项目级偏好覆盖）
4. `User Development Profile`（个人长期偏好）
5. `Team Development Profile`（多用户场景）
6. 当前会话即时推断

说明：`Project Standards` 高于 `Overlay`，因为它是项目客观约束（如架构边界、安全规范），不应被个人偏好覆盖。

#### Platform / Safety Constraints 定义

最高优先级层，不可被任何偏好、标准或覆盖层推翻。包含：

- **VCS 安全**：不 force-push 保护分支（main/master/release）、不删除远程分支（除非用户显式授权）、不改写已推送的提交历史
- **数据安全**：不删除生产数据、不执行未经确认的数据库迁移、不在日志或输出中暴露 secret / PII
- **执行安全**：不执行可能造成不可逆影响的命令（`rm -rf`、`DROP TABLE`、部署到生产环境）除非用户显式确认
- **凭据安全**：不把凭据写入受版本控制的文件、不在 commit message 或 PR body 中暴露 secret
- **沙箱边界**：尊重宿主环境的权限沙箱，不尝试绕过

与 Project Standards 的区别：Platform / Safety 是**跨项目、跨用户**的硬底线，不随项目或个人偏好变化；Project Standards 是某个项目自己的工程约束，可以因项目不同而不同。

#### 明确冲突

如果 overlay 与 profile 明确冲突：

- 直接以 overlay 为准
- 在 handoff 中标记：`project-specific override`

#### 模糊冲突

如果 overlay 语义模糊，但似乎覆盖了 profile：

- 不应直接猜测
- 标成 `gap report` 高影响缺口
- 必要时优先问当前用户

#### profile 与即时推断冲突

如果长期 profile 与当前会话观察冲突：

- 不应直接改 profile
- 记录为 `possible stale preference`
- 进入待确认项

#### 三方冲突（Overlay / User Profile / Team Profile）

- 首先以 `Project Collaboration Overlay` 为准
- 若 Overlay 未涉及，则 `User Profile` 优先于 `Team Profile`
- 若任意一层语义模糊或相互矛盾：不应猜测，标成 `gap report` 高影响缺口，即时问用户

---

### Stale Risk

每条长期偏好都建议记录：

- `source`：`Previously Stated` / `Observed` / `Inferred`
- `last_confirmed`：ISO 8601 日期
- `stale_risk`：`low` / `medium` / `high`

触发逻辑：

| 级别 | 条件 |
|---|---|
| `low` | 用户本会话明确确认过，或最近一个项目中刚稳定沿用 |
| `medium` | 有历史依据，但当前项目没有再次确认，且没有明显冲突信号 |
| `high` | 距上次确认超过 3 个月或跨越 2 个及以上完整项目周期（可配置）；或当前行为明显与历史不一致；或当前项目类型与历史差异很大；或当前会话出现相反表达 |

---

### 偏好导出 / 导入

#### 导出格式

`user-development-profile.json` 结构（每条偏好一个对象）：

```json
{
  "profile_version": "1",
  "exported_at": "<ISO 8601 timestamp>",
  "preferences": [
    {
      "category": "change_strategy",
      "key": "prefer_modify_over_new",
      "value": true,
      "source": "Previously Stated | Observed | Inferred",
      "last_confirmed": "<ISO 8601 date>",
      "stale_risk": "low | medium | high"
    }
  ]
}
```

`unknown` / `deferred` 字段不导出。

#### 导入流程

1. 读取 `user-development-profile.json`（或 `.md`）
2. 按 `stale_risk` 分流：
   - `high`：进入 bootstrap 确认队列
   - `medium`：列为 `Needs Confirmation`，不强制即时问
   - `low`：直接采用
3. 对新项目生成 `Project Collaboration Overlay`，只确认与 profile 的例外项，不改写 profile

#### 导入冲突

如果导入的 profile 与当前项目仓库规则冲突：

- 标记为 `overlay conflict`，列入 gap report
- 即时问用户选择来源

### Profile Sharing Policy

`User Development Profile` 的共享策略默认定义为：

- `sharing_policy: local-only`
- 不自动提交到项目仓库
- 不自动通过 git、云盘或其他同步机制传播
- 不自动从项目仓库拉取他人的 profile 覆盖本地 profile

允许的例外：

- `export-on-demand`
  - 用户显式要求时，skill 可导出 `user-development-profile.json`
  - 导出产物用于手动迁移，不改变默认本地持有策略
- `repo-copy-allowed`
  - 仅当用户明确要求，且项目确有共享 profile 的协作需求时，才允许在 repo 中保存 profile 副本
  - 即便允许 repo 副本，也应明确标记其角色是 `shared copy`，不自动替代用户本地主源

规则：

- Markdown 主文件仍是 profile 主源
- repo 中若存在 profile 副本，默认视为辅助参考，不视为本地主源
- 本地 profile 与 repo 副本冲突时，必须即时问用户，不应静默合并
- v1 默认不实现 profile 自动双向同步

---

### 多用户 / 团队场景

- `User Development Profile` 应按用户区分
- 团队共享环境可增加 `Team Development Profile`
- 优先级见"冲突处理规则"
- 如果无法确认是单用户还是多用户：默认按单用户处理，在 gap report 中标记为可选补充项

---

## Intake Workflow

### Session Initialization Guardrails

intake 的固定前置动作（非长期偏好，每次接手时执行）：

- 检查工作区是否干净
  - 若 dirty 仅因为已知本地 AI sidecar 文件（参见 Artifact Placement & VCS Policy），识别为可接受状态并跳过
  - 若 dirty 因其他改动，建议用户先 `commit` / `stash`，或明确说明保留意图
- 检查是否存在 `pending.md`（intake checkpoint），若有则优先提示继续
- 确认当前分支是否正确
- 确认当前 repo 边界是否清晰
- 确认至少一条最小可运行命令

### Bootstrap Mode

拆为两种独立场景，不应混为一谈：

#### Cold-Start Bootstrap

触发条件（任一即可）：

- 没有历史 profile
- 没有可观察历史行为

规则：

- 不做完整大问卷
- 只询问最小高影响偏好集
- 其余字段标记为 `unknown` / `deferred` / `safe default applied`

建议最小确认集（按优先级排序）：

1. 语言偏好（交接包输出语言 / 沟通语言）
2. 改动策略
3. 构建/测试策略
4. 是否需要逐步确认
5. commit 语言与风格
6. 文档工作流策略
7. 是否避免改动其他开发者最近推进的代码
8. 是否使用分支 / worktree

#### Overlay Initialization

触发条件：已有 profile（不论 stale_risk 分布），但新项目尚未建 overlay。

规则：

- 不重走完整 cold-start bootstrap
- 按 stale_risk 分级处理 profile 中的偏好：
  - `low`：直接采用，无需重新确认
  - `medium`：列为 `Needs Confirmation`，不阻塞 intake，但在涉及该偏好的决策点前需确认
  - `high`：进入即时确认队列，在 intake 早期优先处理
- 只额外询问"当前项目与 profile 的例外项"
- 生成初始 `Project Collaboration Overlay`

说明：新项目没有 overlay 是常态，不应等同于冷启动。真实 profile 大概率是 mixed stale_risk，不应要求全部为 low 才走此路径。

### 接手模式的强规则

接手方必须通过本 skill 在计划模式下接手，并强制遵循：

1. 先做非改动探索
2. 一旦发现高影响缺口，立即问用户
3. 用户回答后，再继续下一轮探索
4. 不允许把关键问题积压到最后统一问
5. 如果用户无法回答，再生成"向交接方追问"的 prompt
6. 关键缺口收敛后，才输出正式接手计划或接手包

### Non-Plan Host Policy

将双模式在非计划模式宿主中的行为正式区分：

- `handoff-intake`
  - `plan-required`
  - 如果宿主不支持计划模式，默认先明确提示当前限制：无法可靠执行增量问询、断点恢复和分阶段收敛
  - 默认推荐用户切换到支持计划模式的宿主再执行 intake
  - 若用户明确要求继续，才进入 `fallback-intake`
  - `fallback-intake` 必须标记 `degraded: true`
  - `fallback-intake` 只允许做有限的只读探索、静态缺口整理和单轮问题收集，不应宣称完成了标准 intake
- `handoff-authoring`
  - `plan-preferred`
  - 若宿主不支持计划模式，可自动降级为静态交接包生成
  - 降级 authoring 仍应尽量输出四段式交接包，但必须标记哪些字段未通过多轮探索确认

补充规则：

- skill 不应把"是否降级继续"的选择完全推给用户；应先给出默认推荐路径，再由用户显式覆盖
- 任何非计划模式下生成的 intake 结果都必须带 `degraded: true`
- 非计划模式下不应生成"已完成标准接手"的结论，只能生成"降级接手草案"或"待继续的接手包"

### 偏好采集策略

已知或可推断的开发习惯，直接列给用户检查，不逐题提问。推荐标签：

- `Previously Stated`：用户明确提过
- `Observed`：长期协作中可稳定观察
- `Inferred`：从仓库文档或上下文推断

当前会话未涉及的习惯，列成 `待补充项`，默认不强制回答。

### 增量问询原则

必须即时问用户的情况：

- 当前缺失会阻塞继续探索
- 当前缺失会改变实现或验证路径
- 当前缺失会影响命令是否能跑
- 当前缺失会影响默认入口判断
- 当前缺失会影响语言或沟通方式
- 当前缺失会影响优先级、范围或责任边界
- 当前缺失会影响 repo / branch / worktree 选择
- 当前缺失会影响用户是否接受当前改动方式

不应立即问的情况：

- 可以继续通过非改动探索发现
- 不影响当前 intake 的推进
- 只是"补了更完整"，但不影响下一步判断

### 向交接方追问的触发条件

只有在以下条件同时满足时触发：

- 缺口是高影响
- 已优先问过当前用户
- 当前用户无法补全
- 仓库和文档也无法发现
- 继续猜测会明显增加绕路风险

此时输出一版可直接转发的 prompt，而不是笼统建议"去问交接方"。

### handoff-authoring / handoff-intake 职责分工

#### `handoff-authoring`

负责：

- 生成 `Live Project / Session Handoff`
- 尽可能补齐 `Project Collaboration Overlay`
- 若已知用户习惯，则补 `User Development Profile`
- 输出 profile 中与当前项目相关的摘要

不要求：一次性把长期 profile 补到完美

#### `handoff-intake`

负责：

- 使用当前 handoff 接手
- 检查实时层是否足够开工
- 识别高影响缺口并即时问用户
- 如果发现 profile/overlay 失真，可生成修订建议

可做但要克制：

- 更新 `Project Collaboration Overlay`
- 提议更新 `User Development Profile`

不应做：在无确认的情况下重写已确认的长期偏好

---

## Handoff Package Schema

### 四段式产物

#### 1. handoff draft

包含：

- 快照身份（Snapshot Identity）— **强制字段**
  - `generated_at`：交接包生成时间（ISO 8601）
  - `workspace_root`：工作区根目录
  - `HEAD_SHA`：当前 HEAD commit hash
  - `dirty_summary`：未提交改动摘要（clean / N files modified / etc.）
  - `current_branch`：当前分支
  - `default_remote_branch`：默认远程分支
  - `env_fingerprint`：关键环境信息摘要（OS、runtime 版本、关键工具版本）
- 交接意图与基线状态（Handoff Intent & Baseline Status）
  - `intent`：`feature` / `bugfix` / `debugging` / `incident` / `migration` / `release-handoff`
  - `baseline_status`：`working` / `partially working` / `intentionally broken` / `unknown`
  - 说明：最小验证失败时，系统应根据 baseline_status 判断是流程失败还是预期状态
- 交接范围（Handoff Scope）
  - `scope_level`：`whole-project` / `module` / `feature` / `bugfix` / `package`（monorepo）
  - `scope_paths`：涉及的目录或模块路径列表（可选，scope_level 非 whole-project 时建议填写）
  - `scope_description`：自由文本，描述本次交接涵盖的具体内容
  - 说明：scope 影响 intake 的探索边界和问询密度——整项目交接需要全面探索，单个 bugfix 只需聚焦相关模块
- 仓库结构（Repo Topology）
  - workspace 根目录是否为 git 仓库
  - 当前是 multi-repo / monorepo / single-repo
  - 哪些命令必须在哪个 repo 中运行
  - monorepo 补充字段（仅 monorepo 时填写）：
    - 本次交接涉及的 package / workspace 列表
    - 各 package 间的依赖关系（哪些 package 依赖哪些）
    - 共享代码/公共 package 的位置
    - package 级别的构建/测试命令（如果与根级不同）
- 分支与工作区状态（Branch Topology）
  - 当前主分支
  - 当前工作分支
  - 其他活跃分支
  - worktree 使用情况
  - 本地未推送提交
- 环境与工具链（Toolchain Health）
  - 每项标记：`installed` / `path verified` / `command validated` / `not validated in this handoff`
- 构建/运行命令（Command Provenance）
  - 每条关键命令标记来源：`from docs` / `from user` / `observed working in this session` / `inferred template`
- 运行时依赖图（Runtime Dependency Map）
  - 启动顺序：哪些服务/进程必须按什么顺序启动
  - 跨 repo 依赖：验证某个功能是否需要先在另一个 repo 启服务
  - 本地代理/隧道：是否需要 proxy、tunnel、port-forward 保持活跃
  - 外部服务可用性：哪些外部依赖在本地开发时需要 mock、替代或真实连接
  - 说明：不同于"知道有哪些依赖"，本字段面向 intake 的实际执行顺序
- 当前阶段目标
- 推荐执行顺序
- 当前入口与验证方式（Preferred Landing Path）
  - `preferred` / `allowed alternatives` / `avoid for this phase`
- 协作边界与硬约束（Temporary vs Durable）
  - 临时 workaround / 当前长期规则 / 本轮为了推进先接受的方式
- `Project Standards & Conventions Summary`（代码质量工具、TypeScript 配置、样式框架、PR 规范、架构约束、安全规范等摘要）
- `Project Collaboration Overlay Summary`（当前项目覆盖摘要）
- `Relevant User Development Profile Summary`（与当前模块相关的 profile 摘要，不整份塞入）
- 语言上下文

#### 2. gap report

每个缺口应记录以下正交字段，而不是把类型、状态、严重度混在一起：

**`kind`（缺口类型）：**

- `missing project facts`：客观事实层缺失，信息存在但未被捕获
- `missing overlay rules`：当前项目协作规则未明确
- `missing user preference confirmations`：已有历史偏好但未经本次确认
- `missing project standards`：项目规范未记录或未发现
- `missing local credentials`：本地凭据/令牌/测试账户缺失
  - 附带必填子字段：需要的 key、获取渠道、安全获取方式、本地放置位置、是否已验证存在
- `missing runtime dependency`：运行时依赖信息缺失

**`status`（当前状态）：**

- `resolved`：已补齐
- `pending user`：仍待当前用户补充
- `pending handoff author`：需向交接方追问
- `deferred`：低优先级，已推迟

**`severity`（严重度）：**

- `blocker`：阻塞继续
- `high`：高概率绕远路
- `low`：建议补充

**`owner`（责任方）：** 当前用户 / 交接方 / 自动可发现

**`next_action`（下一步）：** 自由文本，描述具体应做什么

说明：正交字段让排序、过滤、恢复、测试都更清晰。

#### 3. minimum validation checklist

包含：

- 最小构建/启动步骤
- 最小 smoke test
- 本轮已验证项
- 本轮未验证项
- 哪些命令是本次已实跑（对应 Command Provenance）
- 哪些命令只是模板或未实跑
- 接手后第一轮应优先复核的行为

#### 4. pitfalls and lessons learned

每条记录统一结构：

- `现象`
- `根因`
- `正确做法`
- `误导性信号`
- `后续防呆`

区分：

- `项目特有坑`
- `同类代码项目常见坑`
- `因错误推断用户偏好导致的绕路`（新增）
- `因 repo / branch / overlay 不清晰导致的绕路`（新增）

### 新增 Language Context 段

交接包必须新增 `Language Context`，至少包含：

- `User-facing language`：当前用户/团队主要沟通语言
- `Default handoff output language`：默认交接输出语言
- `Repo doc language`：仓库文档主要语言
- `Code comment language`：代码注释主要语言
- `Issue/PR language`：issue、PR、提交说明主要语言
- `Escalation prompt language`：向交接方追问时默认使用的语言
- `Bilingual needed`：是否需要双语摘要或双语追问

### 通用必填信息

除环境变量、编译命令、依赖/虚拟环境外，必须覆盖：

- workspace / 仓库结构
- 分支与工作区状态
- 工具链与版本
- 包管理 / 构建系统
- 默认启动入口
- 本地开发入口
- 最值得优先改的代码入口
- 测试与验证命令
- 当前阶段目标
- 推荐执行顺序
- 当前禁止/不建议的做法
- 项目规范与惯例（代码质量工具、TypeScript/lint 配置、样式框架、PR 流程、依赖管理、架构约束、安全规范）
- 已知脆弱区域与技术债热点
- 已验证 / 未验证
- 已知风险与临时方案
- 常见失败排查顺序
- 语言上下文

### 强烈建议补充的信息

- 配置优先级与 secret 来源
- 数据库 / 缓存 / 消息队列 / 外部服务依赖
- schema / migration / seed 状态
- 对外接口与契约
- 监控、日志、trace 入口
- 发布、回滚、feature flag
- 本轮踩坑与经验教训
- 哪些方案试过但不建议
- 当前用户与仓库语言是否一致

### 领域分支附加项

- 前端：node 版本、包管理器、dev server、环境注入、mock API、浏览器兼容、TypeScript strict 配置、CSS 框架与样式规范
- 后端：服务入口、端口、数据库、消息系统、迁移、健康检查
- 数据/大数据：调度器、运行窗口、表/分区、回填、数据质量校验
- 嵌入式：toolchain、板卡、烧录、串口/JTAG、硬件版本、外设依赖
- 基础设施：IaC、state backend、凭据、环境隔离、回滚入口
- SDK/库：版本策略、示例工程、兼容矩阵、发布流程
- ML/AI：模型/数据版本、训练/推理入口、GPU/驱动、评测脚本、基线结果

---

## User Development Profile

### 字段定义

#### 改动策略偏好

- 修改现有模块 vs 新增模块
- 最小改动 vs 结构先行
- 是否接受顺手重构
- 是否接受临时 workaround

#### 协作边界偏好

- 非必要是否避免改动其他开发者最近正在推进的代码
- 是否接受在脏工作区上继续开发
- 是否接受 unrelated changes 一并提交

#### 构建与验证偏好

- 每次改动后是否默认跑构建
- 每次改动后是否默认跑测试
- 是否倾向写单元测试
- 偏好 unit / integration / smoke / manual
- 原型阶段是否接受不补自动化测试

#### 自主性与升级偏好

- 卡点时优先探索还是先问用户
- 是否需要逐步确认
- 是否接受 agent 做默认假设

#### 授权操作范围

记录 agent 在无明确确认情况下，可自主执行哪些操作类别。建议每类标注：`auto`（直接执行）/ `confirm`（执行前确认）/ `never`（不可执行）。

- 创建/修改文件
- 删除文件
- 运行只读命令（构建、测试、lint）
- 运行有副作用的命令（push、deploy、数据库迁移）
- 创建分支 / worktree
- 修改公共接口 / 共享模块
- 修改配置或环境文件

说明：本字段与"自主性偏好"（何时问）互补——本字段记录**哪类动作**需要问，而非遇到问题时的升级策略。

#### 工具调用偏好（Tool Invocation Preferences）

记录 agent 执行具体操作时**优先使用什么方式**。与授权操作范围（能不能做）互补——本字段回答**优先用什么做**。

- 代码搜索：优先 rg/fd 还是 code index / LSP
- 符号级改动：优先 LSP/MCP 操作还是文本替换
- 验证方式：优先 repo-native scripts 还是直接命令
- Git 操作：优先本地 CLI 还是平台集成（GitHub CLI / MCP）
- 文件操作：优先专用工具（Edit/Write）还是 shell 命令

#### MCP 调用偏好（MCP Invocation Preferences）

记录 agent 使用 MCP 服务时的授权与偏好。

- Read-only MCP（搜索、查看 issue/PR）：`auto` / `confirm` / `never`
- Write-capable MCP（创建 issue、评论、合并 PR）：`auto` / `confirm` / `never`
- Admin / Prod 面板类 MCP：`auto` / `confirm` / `never`
- 凭据/密钥类服务：是否允许读取元数据但不读取 secret 值

说明：MCP 偏好应与授权操作范围并列存在，不应混入其中。前者决定"怎么探索/怎么执行"，后者只决定"有没有权限"。

#### 风险暴露与解释偏好

- 风险暴露深度：暴露所有潜在问题 / 只暴露关键问题 / 只暴露阻塞项
- 解释深度：只告知做什么 / 告知做什么和为什么 / 包含背景与备选方案
- 决策点是否需要列出备选方案
- 是否希望在实施前先给出改动预览（diff 或摘要）

#### 注释与代码风格偏好

- 注释详细程度
- 是否喜欢示例注释
- 是否接受 TODO/FIXME
- TypeScript 报错处理倾向：遇到 TS 报错时，倾向于①修改代码消除错误、②用 `any` / 类型断言 / `@ts-ignore` 内联绕过，还是③修改 `tsconfig` 放宽对应规则
- Lint 警告处理倾向：遇到 lint 警告时，倾向于①即时修改代码、②用 `eslint-disable` 内联压制，还是③修改 `.eslintrc` 关闭或降级对应规则；原型阶段与生产阶段是否区别对待

#### 前端样式偏好

（仅在涉及前端开发时采集）

- CSS 方法论偏好：Tailwind / UnoCSS / CSS Modules / styled-components / SCSS / 原生 `<style>` 块 / inline style
- 是否接受 utility-first 风格（大量原子 class）
- 是否允许在同一项目中混用多种样式方案
- 动态样式的处理方式偏好：条件 class 拼接 vs inline style vs CSS 变量
- 是否接受在 JS/TS 文件中书写样式逻辑（CSS-in-JS）

#### 提交与版本管理偏好

- commit 频率
- commit message 语言
- commit message 风格
- 是否使用分支
- 是否使用 worktree
- 是否允许 push / 改历史

#### 文档工作流偏好

- 倾向修补现有文档还是新建文档
- 文档命名规范
- 文件名语言
- 正文语言
- 是否使用时间戳
- 时间戳时区
- 默认文档目录
- 临时文档目录
- 是否要求更新索引

#### 沟通风格调制偏好

这部分只记录用户/项目级调制因素，不重复 `AGENTS.md` 的通用人格规则。

- 偏好简洁还是详细
- 偏好先结论还是先背景
- 是否喜欢结构化输出
- 是否喜欢更高频的进度同步
- 是否希望明确写风险 / tradeoff

---

## Project Collaboration Overlay

### 字段定义

记录当前项目对长期 profile 的覆盖项：

- 当前项目的分支策略
- 当前项目的文档策略
- 当前项目的验证强度
- 当前项目是否允许 worktree
- 当前项目是否更偏 patch existing docs
- 当前项目是否要求特殊命名规范
- 当前项目对沟通密度的例外要求

每条覆盖项必须记录来源字段（`from user` / `from docs` / `inferred`）。

### 生命周期

- 在项目首次 handoff / intake 时创建
- 在项目推进中可增量更新
- 项目结束时应归档，而不是删除
- 新项目默认不继承旧 overlay，只继承长期 profile

---

## Artifact Placement & VCS Policy

AI / handoff 产物的版本控制策略需要独立建模，而不是当作 `.gitignore 要不要写` 的细节处理。

### 三层模型映射

| 层 | 记录内容 |
|---|---|
| Project Standards | 项目是否已有 AI 产物的固定目录和 VCS 追踪规则 |
| Project Overlay | 当前项目是否对 AI 产物策略有临时例外 |
| User Profile | 用户跨项目的默认倾向（提交 / 不提交 / 不提交也不改 repo ignore） |
| Live Session | 本轮实际生成了哪些路径、用了哪种排除机制 |

### 字段定义

每类 AI 产物应记录：

- `artifact_class`：handoff package / plan / memory / sidecar doc / generated config
- `default_location`：默认生成路径
- `tracking_policy`：`tracked` / `ignored` / `local-only`
- `ignore_mechanism`：`repo .gitignore` / `global gitignore` / `git info/exclude` / `manual exclusion` / `none`
- `staging_behavior`：`auto-stage` / `never-stage` / `confirm-before-stage`
- `cleanup_policy`：`persist` / `cleanup-on-archive` / `ephemeral`
- `scope`：`project` / `user` / `session`
- `source`：`from user` / `from docs` / `inferred` / `safe default`
- `last_confirmed`：ISO 8601 日期

### 与 Session Initialization Guardrails 的关联

如果工作区 dirty 仅因为已知本地 AI sidecar 文件，不应一律提示 commit / stash，而应识别为"可接受的本地工件状态"并跳过。

### 关键约束

- `.gitignore` 是项目级、受版本控制的配置，修改它更接近 project standard 变更，不应静默执行
- 存在"不提交 AI 文档，也不改 repo ignore"的合法中间态，应正式支持
- VCS 策略确认的触发时机不是 intake 开头，而是"准备在 repo 内生成 AI 文档"或"准备 commit / stage"之前

---

## Project Standards & Conventions

与 `User Development Profile`（个人偏好）和 `Project Collaboration Overlay`（个人偏好的项目例外）不同，本节记录**项目本身的客观规范**——这些规范独立于任何用户偏好存在，是接手方必须了解的工程约束。

### 代码质量与格式化

- 使用的 linter / formatter（ESLint、Prettier、Black、golangci-lint 等）及配置文件位置
- auto-fix 是否被接受（格式化改动是否允许混入功能 PR）
- 是否有 pre-commit hooks，以及跳过时的后果
- 规则严格程度：warning 还是 error，CI 是否强制 lint 通过才能合并
- TypeScript 配置严格程度（`tsconfig` strict 模式是否开启，禁用了哪些规则）
- 项目是否允许 `any`、`@ts-ignore`、`@ts-expect-error`，有无豁免机制
- CSS/样式框架：项目采用的样式方案（Tailwind / UnoCSS / CSS Modules / SCSS / 其他），是否允许混用

### PR 与 Code Review 规范

- PR 粒度预期（功能边界 / 建议行数上限）
- 合并策略：squash merge / rebase / merge commit
- 必要审阅者与批准规则（几人批准 / 谁必须批准）
- Draft PR 使用惯例
- Review comments 的约定：blocking vs non-blocking 是否有标记规范

### 依赖管理规则

- 新增依赖的审批流程（自由添加 / 需讨论 / 需审批）
- lock 文件是否提交到仓库
- 依赖更新策略（手动 / 工具自动 / 周期性批量）
- 是否有禁用的依赖类别或来源

### 架构约束与禁止模式

- 必须遵守的模块边界（哪些层/包不可互相引用）
- 明确禁止的模式或反模式（含原因）
- 访问特定资源必须通过的抽象层
- 已知的"永远不要做 X"硬规则

### 已知脆弱区域 / 技术债热点

- 改动风险高的模块或文件
- 改动前需通知或确认的代码区域（含原因）
- 计划重构但尚未执行的区域（改动时需格外小心）
- 已知绕不开但需要标注的临时 workaround

### 安全与 PII 规范

- 哪些数据属于 PII，禁止写入日志或明文传输
- 输入校验的强制入口（不得绕过）
- 认证/授权的标准模式（不得自行实现替代方案）
- Secret 存放规范（不含来源，来源在"强烈建议"里）
- 禁止硬编码的内容类型

### CI/CD 流水线规范

- PR 合并前必须通过的 CI 检查项
- 自动部署的触发条件与触发分支
- 部署流水线阶段（dev / staging / prod）及每阶段的 gate
- 如何手动触发或取消部署
- 回滚方式与操作入口

### 测试数据管理

- 测试数据来源（fixtures / factories / seeds / mocks / 录制回放）
- 测试数据是否可修改（共享数据集 vs 用例独立数据）
- 是否有专用测试账户或测试环境专属数据集
- 测试数据重置方式

### 隐性知识（Tribal Knowledge）

不在代码或文档里、但接手方必须了解的内容：

- 重要架构决策的背景（ADR 未写但口头已知的"为什么这么设计"）
- 需要找特定人才能了解的领域（含联系方式或升级路径）
- 已验证"走不通"的路径（避免接手方重踩）
- 上手时容易产生的认知误区（非技术坑，而是理解坑）

---

## Context Export & Intake Checkpoint

### 机器可读导出

除 Markdown 交接包外，skill 应支持导出 `context-export.json`：四段式产物的机器可读镜像，用于跨 agent / 跨终端 / 跨 IDE 迁移。

结构建议：

```json
{
  "schema_version": "1",
  "snapshot_identity": { ... },
  "handoff_draft": { ... },
  "gap_report": [ { "kind": "...", "status": "...", "severity": "...", "owner": "...", "next_action": "..." } ],
  "validation_checklist": { ... },
  "pitfalls": [ ... ]
}
```

#### Markdown 与 JSON 的主从关系

- **Markdown 是主源**，人可读、可手工编辑
- **JSON 是派生导出**，由 skill 从 Markdown 生成，不应手工维护
- 如果用户手工修改了 Markdown，JSON 应在下次导出时重新生成，不缓存旧版本
- 发生不一致时以 Markdown 为准
- 两者不要求同时存在：Markdown 必须生成，JSON 按需生成（跨 agent 迁移、程序化消费时）

### Intake Checkpoint

如果 intake 过程中断（session 断开、agent 切换），应支持断点恢复。

#### Canonical location

`<project_root>/.claude/handoff/pending.md`

Fallback：若 `.claude/handoff/` 不存在，放在 handoff package 所在目录下。

#### 检查点内容

- 检查点文件：`pending.md`
- 记录内容：
  - 当前停在哪个探索阶段
  - 已确认的偏好和缺口
  - 正在等待用户回答的高影响问题
  - 下一步计划执行的动作
- 恢复规则：
  - 新 session 启动时，如果检测到 `pending.md`，优先提示用户继续而不是重头开始
  - 已确认的偏好不应重问
  - 未完成的高影响缺口应优先处理

---

## Implementation Changes

### Public Repository Layout

如果将该 skill 作为公开仓库维护，建议采用"仓库级文档"与"skill 运行目录"分层结构：

```text
code-handoff-repo/
  README.md
  LICENSE
  docs/
    architecture.md
    plan.md
    decisions.md
    examples/
      frontend-example.md
      backend-example.md
      embedded-example.md
  skills/
    code-handoff/
      SKILL.md
      agents/
        openai.yaml
      references/
      scripts/
      assets/
  fixtures/
    sample-handoffs/
  tests/
    golden/
```

原则：

- 仓库根目录的 `README.md`、`docs/`、`tests/` 面向人类维护者与公开协作者
- 真正给 agent 使用的 skill 内容集中在 `skills/code-handoff/`
- 设计草案、演化计划、ADR、使用示例放在 `docs/`，不放进 skill 的 `references/`
- `references/` 只保留运行时真正会被加载的规则、schema 和模板
- 即便仓库当前只维护一个 skill，也建议保留 `skills/code-handoff/` 这一层，避免未来扩展时重构目录

### Skill 文件结构

建议 skill 目录包含：

**现有文件：**

- `SKILL.md`：英文；说明双模式、计划模式、增量问询、语言规则、三层模型
- `references/core-schema.md`：通用交接包字段（四段式骨架）
- `references/language-context.md`：语言上下文规则与默认行为
- `references/project-profiles.md`：各代码领域分支检查项
- `references/intake-workflow.md`：接手方循环式 intake 流程
- `references/question-priority.md`：哪些缺口必须即时问用户
- `references/pitfalls-format.md`：踩坑记录统一格式
- `references/gap-severity.md`：缺口严重度与状态规则
- `references/prompt-templates.md`：向交接方追问的 prompt 模板，含多语言模板
- `agents/openai.yaml`

**新增文件：**

- `references/user-development-profile.md`：长期用户开发习惯 schema（含授权操作范围、风险/解释偏好、前端样式偏好）
- `references/project-standards-conventions.md`：项目规范与惯例（代码质量、TypeScript/lint、样式框架、PR 流程、依赖管理、架构约束、安全/PII、CI/CD、测试数据、隐性知识）
- `references/project-collaboration-overlay.md`：项目级覆盖层规则与生命周期
- `references/repo-and-branch-topology.md`：repo/workspace/branch/worktree 检查项
- `references/toolchain-health.md`：工具链状态与命令来源规则
- `references/documentation-workflow.md`：文档修补 vs 新建、命名规范、目录策略
- `references/communication-style-modulators.md`：用户沟通风格调制因素
- `references/session-initialization-guardrails.md`：intake 前置守则
- `references/artifact-placement-vcs-policy.md`：AI 产物 VCS 策略与字段定义
- `references/tool-mcp-invocation-preferences.md`：工具与 MCP 调用偏好 schema
- `references/context-export-schema.md`：机器可读导出格式与 intake checkpoint 规范

### 宿主能力声明与降级

skill 应在入口（`SKILL.md` 和 `agents/openai.yaml`）中声明运行前提：

**完整能力要求：**

- 可访问文件系统（读/写/搜索）
- 可执行 shell 命令
- 支持计划模式
- 支持增量问询（多轮对话）

**降级模式：**

如果宿主环境不满足完整要求（例如无文件系统访问、单轮对话限制），skill 应自动降级为：

- 只输出静态 handoff markdown，不执行探索
- 在输出中标记 `degraded: true` 和缺失的能力
- 不尝试 intake 循环
- 对 `handoff-intake` 先提示推荐切换到支持计划模式的宿主，仅在用户明确要求时才进入 `fallback-intake`
- 对 `handoff-authoring` 可直接进入静态交接包生成，但要明确哪些字段缺少多轮确认

### Skill 行为要求

- 默认输出交接包，不只输出建议
- 默认支持双向流程
- 接手模式强制计划模式
- 接手模式必须先执行 Session Initialization Guardrails
- 接手模式必须增量问询，不能把关键问题积压到最后
- 无历史 profile 时进入 bootstrap mode，不做全量问卷
- 高影响缺口先问当前用户，再考虑追问交接方
- intake 早期必须确认语言偏好（bootstrap 最小集第一项）
- 若仓库语言与用户语言不一致，必须显式记录
- 对话和交接摘要跟随用户语言
- "踩过的坑"必须单独成段
- 明确区分：已验证 / 未验证 / 已补齐缺口 / 待用户补充 / 需交接方补充
- 不应静默重写已确认的长期 profile 偏好
- profile / overlay / project standards 冲突必须按六级优先级裁定，不应猜测
- AI 产物 VCS 策略确认应在"准备生成文档"或"准备 stage/commit"时触发，而不是 intake 开头
- 支持 intake checkpoint：中断后可从 `pending.md` 恢复
- 支持 `context-export.json` 机器可读导出
- 宿主能力不足时自动降级为静态输出模式

---

## Test Plan

### 核心验证场景

**语言场景：**

- 用中文用户 + 英文仓库项目验证：
  - skill 会尽早确认语言偏好
  - 交接包中文输出、命令和标识保持原文
- 用英文用户 + 中文仓库项目验证：
  - skill 会显式记录语言不一致
  - 必要时提供双语追问 prompt

**领域场景：**

- 用前端项目验证：发现环境注入或 dev server 缺口时，会在 intake 中立即问
- 用后端项目验证：发现数据库/迁移信息缺失时，会立即问用户
- 用嵌入式项目验证：发现板卡版本或烧录方式缺失时，会立即问用户
- 用数据/大数据项目验证：发现调度窗口、回填方式或数据源权限缺失时，会立即问用户
- 用已有 handoff 项目验证：
  - skill 不会等到最终总结才首次抛出关键问题
  - 能把"坑与教训"单独抽出来

**项目规范场景：**

- 用前端项目验证：能捕获 TypeScript strict 配置、CSS 框架、lint 规则，并正确区分"项目规范"（客观约束）与"用户偏好"（个人倾向）
- 用有架构约束的项目验证：能识别模块边界规则和"永远不要做 X"的硬约束，并放入 Project Standards 而非 overlay
- 验证隐性知识：intake 能识别文档和代码中未覆盖的 tribal knowledge 缺口，并标记为高影响 gap

**三层模型场景：**

- 冷启动：没有历史 profile 时，不会退化成完整大问卷，只询问最小高影响集（含语言偏好）
- profile 导出/导入：老项目导出的长期偏好可被新项目复用，`stale_risk: high` 的字段进入确认队列不被静默采用
- overlay 覆盖 profile：项目级例外能正确覆盖长期偏好，handoff draft 明确标注 `project-specific override`
- stale risk 更新：当前行为与历史偏好冲突时，不会静默改 profile，会标记为 `possible stale preference`
- 四段式兼容性：新增字段都能并入现有四段式，不会膨胀成第五段
- 多用户场景：不会把 A 用户的 profile 误用到 B 用户，可按用户/团队区分 profile

**对抗性 / 边界场景：**

- 项目标准与用户偏好冲突：project standard 禁止 `any`，但用户 profile 倾向用 `any` 绕过——应以 project standard 为准
- 带病交接：交接目标就是调试 broken baseline（`baseline_status: intentionally broken`）——最小验证失败不应被当成流程失败
- 多 repo + 多服务联调：启动顺序错误导致 smoke test 失败——应通过 Runtime Dependency Map 引导正确顺序
- 缺凭据但其余环境齐全：凭据缺失被标为 `missing local credentials` 并附获取路径，不阻塞其他 intake 探索
- 有 profile 无 overlay（Overlay Initialization）：不应触发 cold-start bootstrap，应只确认项目例外项
- 本地 AI 文档导致 dirty worktree：Session Initialization Guardrails 应识别已知 AI sidecar 并跳过 commit/stash 提示
- 只允许 read-only MCP：write MCP 调用应被拦截，不应绕过 MCP 偏好直接执行
- profile 已知但 tool/MCP 偏好缺失：应标为 gap 并在需要调用时即时问，而不是在 intake 开头批量问

### 接受标准

- skill 本体文档全部为英文
- 交接包输出语言默认跟随用户
- 接手方在 intake 中会被及时询问关键缺失，而不是最后才看到清单
- 最终交付仍是四段式交接包
- `Language Context` 为正式段落，不是备注
- "已验证 / 未验证 / 缺失 / 待追问"边界清晰
- "踩过的坑及教训"单独存在
- 无 profile 时进入 bootstrap mode，不触发全量问卷
- profile / overlay 的来源和 stale_risk 字段完整
- 冲突场景有明确标注，不静默猜测
- gap report 每条记录包含正交字段：kind / status / severity / owner / next_action
- handoff draft 必含 Snapshot Identity（generated_at、HEAD_SHA 等）
- 带病交接（`baseline_status: intentionally broken`）时，最小验证失败不被当成流程失败
- AI 产物 VCS 策略不会静默修改 `.gitignore`
- intake 中断后可从 checkpoint 恢复，不重问已确认偏好

---

## Assumptions

- v1 仅覆盖代码开发项目，不覆盖非代码通用领域
- skill 本体统一用英文编写
- 交接包默认跟随当前用户语言输出
- 代码标识、命令、路径、配置键始终保持原文
- 默认交接与接手都由同一个 skill 支持
- 默认接手方应通过本 skill 在计划模式下完成 intake
- 默认高影响缺口需要在 intake 过程中立即向用户提问
- 默认只有在用户无法补全时，才生成向交接方追问的 prompt
- 默认采用"通用骨架 + 领域分支"，不拆成完全独立的领域 skill
- `User Development Profile` 在 v1 中按用户区分，团队共享场景可选引入 `Team Development Profile`
- `Project Collaboration Overlay` 不跨项目继承，只继承长期 profile
- Markdown 是 profile 主源，JSON 是导出格式，不手工维护
- stale_risk 默认阈值：3 个月或 2 个完整项目周期，可在 profile 中配置覆盖
- `Project Standards & Conventions` 独立于 `User Development Profile` 和 `Project Collaboration Overlay`，记录项目客观规范，不受用户偏好影响
- 前端样式偏好和 TypeScript/lint 偏好同时存在于 User Development Profile（个人跨项目偏好）和 Project Standards（项目实际采用的方案）两个层面，两者不应混淆
- 冲突优先级矩阵为六级：platform/safety > project standards > project overlay > user profile > team profile > current inference
- "没有 overlay"不等于冷启动，新项目仅需 overlay initialization，不应重走 cold-start bootstrap
- `.gitignore` 是受版本控制的项目配置，不应被 skill 静默修改
- AI 产物存在"不提交，也不改 repo ignore"的合法中间态
- 工具 / MCP 调用偏好与授权操作范围是并列关系：前者决定"怎么做"，后者决定"能不能做"
- 带病交接（baseline intentionally broken）是合法场景，skill 应显式支持
- intake 应支持中断恢复，不应要求一次性完成
- Platform / Safety Constraints 是跨项目、跨用户的硬底线，不随偏好或标准变化
- 交接包的 Markdown 是主源，JSON 是派生导出；不一致时以 Markdown 为准
- Overlay Initialization 不要求 profile 全部为 `stale_risk: low`，mixed stale_risk 按级分流处理
- Handoff Scope 影响 intake 探索边界：整项目需全面探索，单 bugfix 只聚焦相关模块
- `pending.md` 的 canonical location 为 `<project_root>/.claude/handoff/pending.md`
