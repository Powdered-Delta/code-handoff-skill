# Language Context

Every handoff package must include a `Language Context` section as a first-class formal section, not a footnote.

---

## Required Fields

| Field | Description |
|---|---|
| `user_facing_language` | Primary communication language of the current user / team |
| `default_handoff_output_language` | Default language for handoff package output |
| `repo_doc_language` | Primary language of repository documentation |
| `code_comment_language` | Primary language of code comments |
| `issue_pr_language` | Primary language of issues, PRs, and commit messages |
| `escalation_prompt_language` | Default language for prompts directed at the handoff author |
| `bilingual_needed` | Whether bilingual summaries or bilingual escalation prompts are required |

---

## Skill Body Language

The skill body (SKILL.md, all references, agents/openai.yaml, prompt templates, internal workflow rules) is always written in English.

Reasons:
- Maximum reusability across projects, teams, and languages
- Broader trigger coverage
- Easier cross-project / cross-team sharing and extension

---

## Handoff Package Output Language

Handoff package output defaults to the current user's language.

The following items always stay in their original form regardless of output language:
- Code identifiers
- File paths
- Shell commands
- Config keys
- API / schema names
- Environment variable names

---

## Language Mismatch Handling

| Situation | Default behavior |
|---|---|
| Conversation language | Follow current user |
| Handoff summary language | Follow current user |
| Repo-native naming | Keep original |
| Escalation prompts to handoff author | One version in current user language; if repo/team primary language differs, append a version in that language |

---

## Timing

Language preference must be confirmed **early in intake** — it is the first item in the Bootstrap minimum confirmation set, because it affects the entire handoff package's output format and all subsequent communication.

If user language and repo language differ, record explicitly in the `Language Context` section. Do not silently pick one or the other.

---

## Bilingual Escalation Prompts

When `bilingual_needed: true`:
- Include a version in the user's primary language
- Include a version in the repo/team's primary language
- Label each version clearly so the user can choose which to forward

See `references/prompt-templates.md` for bilingual prompt template examples.
