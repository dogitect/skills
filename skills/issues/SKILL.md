---
name: issues
description: Handle engineering intake and GitHub Issues or pull requests. Draft, edit or review records, open a Draft PR, check metadata and evidence, or verify a merge or closure. Skip general advice, standalone code review without a PR and unrelated prose.
license: MIT
---

# Issues and pull requests

Apply the global **GitHub and Git**, **Work records** and **Delivery** instructions and local requirements. Identify the repository, requested outcome and permitted actions. If a required skill is missing, report it and pause the dependent steps.

## Choose the stopping point

- **Private draft.** Return the requested copy and flag gaps separately. For offline work use supplied facts only. Opening a GitHub Draft PR is a live write.
- **Read-only review or verification.** Return findings, evidence and gaps. Do not edit, comment, submit a review, close a record or clean up branches.
- **Authorised action.** Check each intended write against current and standing authority, including any automatic effects. Reuse valid approval within scope. Stop before an unapproved or uncertain effect.

## Select the record

Determine whether the applicable policy requires an Issue for this work. Disabled Issues, a template or missing access cannot establish an exemption.

- Where required, use [Issue handling](references/issues.md) for intake, classification, [performance comparisons](references/issues.md#compare-performance) and [progress comments and closure](references/issues.md#record-progress-or-close). If a required record cannot be secured, report the blocker and pause dependent implementation. Independent checks may continue.
- For exempt work, skip Issue searches, creation, classification, references, updates and closure. Never create a placeholder or move tracking elsewhere. Record scope, checks, evidence and outstanding work in the applicable PR or authorised handover.
- Follow the [Issue reference formats](references/pull-requests.md#link-the-issue) for commits and PR descriptions. Use [Pull request handling](references/pull-requests.md) for PRs and integration in either case. Keep all applicable assignment, label, signature, review, security and delivery requirements.
- Handle applicable work records here. Route Release Notes and versioned delivery to `release`.

## Establish facts before a live operation

Check that the authenticated system `gh` supports the required commands, flags and fields. Report gaps without changing tools or permissions. Use the confirmed host and `repo` (`OWNER/REPO`) throughout. Check identity, visibility, permissions, repository capabilities and relevant categories. Check assignment eligibility when an assignment is in scope. Resolve `assignee` from the applicable policy, independently of the signed-in account.

```sh
gh api user --jq .login
gh repo view "$repo" --json nameWithOwner,visibility,hasIssuesEnabled,isArchived,viewerPermission
gh api "repos/$repo/assignees/$assignee"
gh api --paginate "repos/$repo/labels" --jq '.[].name'
```

Where applicable, confirm a linked Issue by repository, number, content and history. The Issues API also returns PRs. A `pull_request` field in `gh api "repos/$repo/issues/$number"` identifies one. Never substitute a nearby number or an unrelated record.

## Write for the next reader

Use plain British English. Put the specific problem or effect in the title. Prefer short paragraphs, numbered steps for sequences and a checklist only for independent criteria. Use backticks for identifiers and direct links for relevant evidence. Remove empty sections, slogans, emoji, repeated summaries and speculative claims. Adapt the density to the change and respect required project fields.

## Check an authorised write

For body changes, prepare the text in a private Markdown file. Inspect links and local asset references for unintended uploads. Re-read the latest record before editing, apply only the requested changes and compare the saved text, identity, state and metadata with the intended result. Preserve unrelated content and fields.

On a timeout or partial write, search and read back before deciding whether anything remains to do. Distinguish unavailable fields from failed lookups. Return the verified URL, state, outcome and unresolved criteria, or the exact blocker. Keep proposed changes separate from observed results.
