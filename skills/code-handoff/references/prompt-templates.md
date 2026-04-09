# Prompt Templates — Escalation Prompts to the Handoff Author

This file provides ready-to-forward prompt templates for asking the outgoing engineer to fill in gaps that the incoming engineer and repository cannot resolve.

---

## When to Use These Templates

Only generate an escalation prompt when all of the following are simultaneously true:

1. The gap is high-impact (`severity: blocker` or `high`)
2. The current user (incoming engineer) has already been asked
3. The current user cannot supply the information
4. The repo and documentation cannot reveal it
5. Continuing to guess would significantly increase detour risk

Do not produce a generic "go ask the handoff author" suggestion. Produce the actual ready-to-forward prompt.

---

## Template: Single Gap Escalation (English)

```
Hi [Handoff Author Name or "team"],

I'm picking up [project name / feature / module] and I've hit a gap that I
can't resolve from the code or docs. Could you help me with the following?

**Gap:** [one-line description of what is missing]

**Why it matters:** [one sentence explaining what will be blocked or wrong if not resolved]

**What I've already tried / checked:**
- [step 1]
- [step 2]

**Specifically, I need to know:**
[concrete question — be specific, e.g., "What is the command to start the dev server?" not "How does dev work?"]

Thanks,
[Incoming Engineer Name]
```

---

## Template: Multiple Gaps Escalation (English)

```
Hi [Handoff Author Name or "team"],

I'm picking up [project name / feature / module] and I have a few gaps that
I can't resolve from the code or docs. Could you help?

**1. [Gap title]**
Why it matters: [one sentence]
What I need: [specific question]

**2. [Gap title]**
Why it matters: [one sentence]
What I need: [specific question]

**3. [Gap title]**
Why it matters: [one sentence]
What I need: [specific question]

I've already checked: [repo docs location, config files, etc.]

Thanks,
[Incoming Engineer Name]
```

---

## Template: Single Gap Escalation (Chinese)

```
你好，[交接方姓名 / 团队名]，

我正在接手 [项目名 / 功能 / 模块]，遇到了一个无法从代码或文档中找到答案的缺口，
能帮我确认一下吗？

**缺口：** [一句话描述缺少什么]

**影响：** [一句话说明如果没有这个信息，会阻塞或误导什么]

**已经排查过的内容：**
- [步骤 1]
- [步骤 2]

**具体需要知道的是：**
[具体问题——要明确，例如："启动开发服务器的命令是什么？"而不是"开发怎么跑？"]

谢谢，
[接手方姓名]
```

---

## Template: Multiple Gaps Escalation (Chinese)

```
你好，[交接方姓名 / 团队名]，

我正在接手 [项目名 / 功能 / 模块]，有几个无法从代码或文档中找到答案的缺口，
能帮我一起确认一下吗？

**1. [缺口标题]**
影响：[一句话]
需要知道：[具体问题]

**2. [缺口标题]**
影响：[一句话]
需要知道：[具体问题]

**3. [缺口标题]**
影响：[一句话]
需要知道：[具体问题]

已经排查过：[仓库文档位置、配置文件等]

谢谢，
[接手方姓名]
```

---

## Template: Bilingual Escalation (when `bilingual_needed: true`)

When the user's primary language and the repo/team's primary language differ, generate both versions and label them clearly so the user can choose which to forward.

```
--- Version A: [User's language] ---
[Insert appropriate single-language template above]

--- Version B: [Repo/team's language] ---
[Insert appropriate single-language template above]
```

---

## Template: Minimal Credential Request

Use this when `missing local credentials` is the gap and the acquisition channel involves contacting the outgoing engineer directly.

```
Hi [Handoff Author Name],

To get the [project name] environment working locally, I need access to:

- **[Credential name]** (e.g., `STRIPE_TEST_KEY`) — needed for [what it enables]
  Secure channel preference: [team password manager / encrypted message / etc.]

Could you share this when you have a moment? I'll store it in [.env.local / ~/.config/...].

Thanks,
[Incoming Engineer Name]
```

---

## Customization Notes

- Fill in all brackets before forwarding
- Remove any items from the "what I've already tried" list that are not applicable
- For the Chinese templates: adapt formality level to match team culture (the templates above use a neutral-formal tone)
- If the gap resolution will affect architecture decisions or change scope, make that visible in the "why it matters" sentence — do not downplay it
