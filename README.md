# My Agent Skills

Skills I use with AI coding agents. Each one follows the [Agent Skills](https://agentskills.io/) format.

## Install

The skills are plain `SKILL.md` folders and do not depend on one agent app. Replace `<owner>/<repo>` with this repository.

**Any agent supported by [skills.sh](https://skills.sh/):**

```bash
npx skills add <owner>/<repo>
npx skills add <owner>/<repo> --skill work-report
```

**Claude Code, by hand:** run this from the root of this repository. It makes the skill available in every project.

```bash
mkdir -p ~/.claude/skills
cp -R skills/work-report ~/.claude/skills/
```

**OpenBot:** paste the link of this repository in the Marketplace skill search. The repository must be public.

`code-review` works best in an agent that supports subagents. Rules that must always apply belong in the agent's instructions file, such as `CLAUDE.md` or `AGENTS.md`, not only in a skill.

## My skills

| Skill | Use it for |
| --- | --- |
| `production-readiness` | Security, performance, cost, business goal, maintainability, and capacity before a release |
| `work-report` | One short report per module, without fragmented checkpoints |
| `dependency-decision` | A proposal and approval before any new dependency |
| `frontend-sense` | UI and UX decisions before and during frontend work |

## Adapted from my mentor

These come from [indrazm/personal-skills](https://github.com/indrazm/personal-skills) at commit `f77783bb9df204c927200770efd7d0162d1496f1`, under the [MIT License](licenses/indrazm-personal-skills-MIT.txt).

| Skill | Changes |
| --- | --- |
| `cheap-ui-audit` | None |
| `code-review` | None |
| `debugging` | None |
| `engineering-decision` | None |
| `micro-animation` | None |
| `optimistic-ui` | Added server-confirmed mutations for stock, payment, and ledger work |
| `optimize-ci` | None |
| `test-audit` | None |

When a skill changes, update this table in the same commit.

## Check for upstream updates

https://github.com/indrazm/personal-skills/compare/f77783bb9df204c927200770efd7d0162d1496f1...HEAD

After taking an update, replace the commit hash in this file.

## Skill format

Frontmatter with `name` and `description`, then: purpose, When to Use, workflow or rules, Red Flags, Gotchas. Long examples go in `references/`, repeatable commands in `scripts/`.
