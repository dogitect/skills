---
name: issues
description: Handle engineering intake and GitHub Issues or pull requests. Draft, edit or review records, open a Draft PR, check metadata and evidence, or verify a merge or closure. Skip general advice, standalone code review without a PR and unrelated prose.
license: MIT
---

# Issues and pull requests

Apply **GitHub and Git**, **Work records** and **Delivery** in the global AGENTS.md and the repository's local requirements. Identify the requested action, repository, intended outcome, evidence and any existing record. For offline work use supplied facts only. Private drafts and read-only reviews end with copy or findings. A GitHub Draft PR is a live record. Distinguish a request for text from authority to create it.

## Select the record

- For engineering intake, classification, progress or closure, follow [Issue handling](references/issues.md).
- For PR text, creation, review, changes, integration or post-merge verification, follow [Pull request handling](references/pull-requests.md). Follow the Issue guide too if its record needs work.
- For releases, handle the linked Issue and PR here. Route Release Notes and versioned delivery to `release`.

## Establish facts before a live operation

Use the confirmed host and `repo` (`OWNER/REPO`) throughout. Check identity, repository capabilities and existing categories. Check assignment eligibility when an assignment is in scope. Resolve `assignee` from the applicable policy, independently of the signed-in account.

```sh
gh api user --jq .login
gh repo view "$repo" --json nameWithOwner,visibility,hasIssuesEnabled,isArchived,viewerPermission
gh api "repos/$repo/assignees/$assignee"
gh api --paginate "repos/$repo/labels" --jq '.[].name'
```

Confirm a linked Issue by repository, number, content and history. The Issues API also returns PRs. A `pull_request` field in `gh api "repos/$repo/issues/$number"` identifies one. Never substitute a nearby number or an unrelated record.

## Write for the next reader

Use plain British English. Put the specific problem or effect in the title. Prefer short paragraphs, numbered steps for sequences and a checklist only for independent criteria. Use backticks for identifiers and direct links for relevant evidence. Remove empty sections, slogans, emoji, repeated summaries and speculative claims. Adapt the density to the change and respect required project fields.

## Check the result

Prepare the body in a private Markdown file. Inspect links and local asset references for unintended uploads. Re-read the latest record before editing, apply only the requested changes and compare the saved text, identity, state and metadata with the intended result. Preserve unrelated content and fields.

On a timeout or partial write, search and read back before deciding whether anything remains to do. Distinguish unavailable fields from failed lookups. Return the verified URL, state, outcome and unresolved criteria, or the exact blocker. Keep proposed changes separate from observed results.
