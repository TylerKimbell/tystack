# tystack: agent instructions

tystack is a public plugin of general agent skills. `README.md` is for people who install it; this file is for changing it. `CLAUDE.md` only imports this file, and the plugin validator's warning about it is expected.

## What belongs here

- **General skills only.** A skill works in any project with no setup. One that needs a company's process, a project's layout, or one project's config belongs in that project.
- **Nothing that names a company,** its product, its people, or its clients. Examples and fixtures use invented names. Real transcripts used as eval fixtures stay in the ignored `evals/<name>/local/`.
- **Works in Claude and Codex.** A skill names a Claude-only tool beside a generic form and a fallback, for example "start a helper agent (in Claude Code, the Agent tool); with no helper agents, do the step yourself".
- **A project's instructions win** where they conflict with a skill's defaults.

## Change together

| When this changes | Also update, in the same change |
|---|---|
| A skill's behavior | `version` in `.claude-plugin/plugin.json`. Installed copies update only when it changes |
| A skill is added, renamed, or removed | The skills table and install text in `README.md`, and the descriptions in `plugin.json` and `marketplace.json` |
| Whether a skill runs on request only | `disable-model-invocation` in its `SKILL.md`, `allow_implicit_invocation` in its `agents/openai.yaml`, and its row and the install text in `README.md` |
| A skill's name, purpose, or trigger | Its `SKILL.md` description, and the `interface` text in its `agents/openai.yaml` |
| A skill that has `evals/<name>/` | The spec or fixtures the change outdates |
| A skill adapted from another project | The attribution comment in its `SKILL.md`, and the credits in `README.md` and `LICENSE` |

## Checks

Run these before a commit. CI runs both.

- `python3 evals/<name>/check.py` for each skill that has evals.
- `claude plugin validate .`

## Rules

- Push and merge only when the user asks. A change goes through a pull request, merged with a merge commit.
- Load `unslop` before your first reply in a session (read `skills/unslop/SKILL.md` where it is not installed). Apply it to everything a person reads: replies, skill text, docs, PR text, and commit messages.
