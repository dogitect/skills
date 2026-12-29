# Skills

My personal collection of [Agent Skills](https://agentskills.io/specification) for Codex and other compatible agents. I build and refine these skills for tasks I regularly handle as an AI & Cloud Solutions Architect.

## Available Skills

Each skill has its own folder under [`skills/`](skills/) and can be installed independently.

| Skill | What it does |
| --- | --- |
| [`write`](skills/write/SKILL.md) | Drafts, rewrites and reviews English articles, essays and technical explainers. |
| [`release`](skills/release/SKILL.md) | Plans release batches, writes GitHub release notes and checks signed releases. |
| [`issues`](skills/issues/SKILL.md) | Drafts and reviews GitHub issues and pull requests, checks metadata and verifies merges. |

Choose the skill by what you want to produce. For example, use `release` for release notes and `write` for an article about the same changes.

The workflows refer to your own agent and repository instructions. You can use each skill on its own. If another skill is mentioned, use it for that part of the work when available. For live GitHub work, use an authenticated `gh` and check the permissions and approvals for the repository. You can draft text offline from the facts you supply.

## Install in Codex

Install a skill by name with the [GitHub CLI](https://cli.github.com/manual/gh_skill_install). This example makes `write` available across your projects.

```sh
gh skill install dogitect/skills write --agent codex --scope user
```

Use `--scope project` to install it in the current project only.

## License

[MIT](LICENSE) © Leon Xia
