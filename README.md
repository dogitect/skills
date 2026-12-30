# Skills

My personal collection of [Agent Skills](https://agentskills.io/specification) for Codex and other compatible agents. I build and refine these skills for tasks I regularly handle as an AI & Cloud Solutions Architect.

## Available Skills

Each skill has its own folder under [`skills/`](skills/) and can be installed independently.

| Skill | What it does |
| --- | --- |
| [`write`](skills/write/SKILL.md) | Drafts, rewrites and reviews English articles, essays and technical explainers. Can also produce a voice brief. |
| [`release`](skills/release/SKILL.md) | Plans release batches, writes GitHub release notes and checks signed releases. |
| [`issues`](skills/issues/SKILL.md) | Drafts and reviews GitHub issues and pull requests, checks metadata and verifies merges. |

Choose the skill by what you want to produce. For example, use `release` for release notes and `write` for an article about the same changes.

Your agent and repository instructions determine which actions are authorised. A suggested companion skill is optional unless those instructions or the task require it. If a required skill is missing, report it and pause only the steps that depend on it. Independent checks can continue.

You can draft text offline from supplied facts. For live GitHub work, confirm the account, repository, permissions and approvals. Check that the installed `gh` supports the commands, options and fields you need. Report gaps without changing the installation or switching to an unauthorised tool.

## Install in Codex

Before installing, check `gh skill install --help` for support in your [GitHub CLI](https://cli.github.com/manual/gh_skill_install). This example makes `write` available across your projects.

```sh
gh skill install dogitect/skills write --agent codex --scope user
```

Use `--scope project` to install it in the current project only.

## License

[MIT](LICENSE) © Leon Xia
