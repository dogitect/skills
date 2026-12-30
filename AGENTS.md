# Maintaining Skills

## Project Overview

This collection provides independent methods for GitHub work, versioned releases and English writing. Keep the three entry points easy to distinguish by the result the user wants.

## Architecture

Each directory under [skills](skills/) is an installation unit. Keep its trigger and routing in `SKILL.md`, its interface metadata in `agents/openai.yaml` and its detailed procedures in local `references/`. The [README](README.md) covers selection and installation. The [tests](tests/) contain fictional briefs and assessment criteria.

## Development & Verification

- Parse each changed entry's YAML front matter and interface file. Match `name` to the directory and check `description`, `interface.display_name` and `interface.short_description` against the task. Check relative links and heading anchors, excluding literal examples. Resolve each skill's references within its own directory.
- Check the relevant [Issue and PR](tests/issues.md), [release](tests/release.md) or [writing](tests/scenarios.md) cases. Use the [evaluation procedure](tests/evaluation.md) to separate automatic selection, behaviour after explicit invocation and result quality. Record what was observable and which checks remain untested.

## Project-specific Constraints

Keep names stable and examples fictional. Keep private samples, account details, policy exceptions and evaluation logs out of the repository. Refer to applicable instructions for authority. Maintenance does not include installing or syncing skills, changing client settings, running example commands or acting on live records.
