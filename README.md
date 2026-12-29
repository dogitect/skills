# Skills

My personal collection of [Agent Skills](https://agentskills.io/specification) for Codex and other compatible agents. I build and refine these skills for tasks I regularly handle as an AI & Cloud Solutions Architect.

## Available Skills

Each skill has its own folder under [`skills/`](skills/) and can be installed independently.

| Skill | What it does |
| --- | --- |
| [`write`](skills/write/SKILL.md) | Drafts, rewrites and reviews English articles, essays and technical explainers. |
| [`release`](skills/release/SKILL.md) | Plans release batches, writes GitHub release notes and checks signed releases. |
| [`issues`](skills/issues/SKILL.md) | Drafts, finds and maintains GitHub work records through the GitHub CLI. |

## Install in Codex

Install a skill by name with the [GitHub CLI](https://cli.github.com/manual/gh_skill_install). This example makes `write` available across your projects.

```sh
gh skill install dogitect/skills write --agent codex --scope user
```

Use `--scope project` to install it in the current project only.

## License

[MIT](LICENSE) © Leon Xia
