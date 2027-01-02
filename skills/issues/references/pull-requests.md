# Pull request handling

For private copy, use the supplied scope and available evidence and stop at the draft. For read-only work, use the relevant checks and return findings. Use write instructions only for authorised actions.

## Establish the change

Find existing PRs by the intended base and source branch. Verify the head repository, exact commits and diff. Where policy requires an Issue, confirm the link and its acceptance criteria. For exempt work, use the approved scope and the PR's own evidence. Check the actual merge path in the project instructions. Use the unqualified branch name for `headBranch` and verify the head owner separately. Use the view below before edits, after each write and again before integration.

```sh
gh pr list -R "$repo" --state all --base "$base" --head "$headBranch" --json number,url,state,headRefOid,headRepository,headRepositoryOwner
gh pr view "$pr" -R "$repo" --json number,url,title,body,baseRefName,baseRefOid,headRefName,headRefOid,headRepository,headRepositoryOwner,isDraft,state,assignees,labels,reviewDecision,reviews,statusCheckRollup,commits,mergedAt,mergeCommit
gh pr diff "$pr" -R "$repo"
```

For a review, compare the full diff from the merge base of the actual target and reviewed head to that head. Check for truncated or incomplete results. Trace each material change to the agreed scope or a necessary dependency. Match every acceptance criterion to evidence or a gap. Check actual consumers and automatic effects. Report concrete defects with location, impact and a reproducer where possible. Identify missing evidence and residual risk even when no defect is found. A review request alone calls for findings, without submitting a remote review.

## Link the Issue

When tracking is required, use the Issue number for both references. For example, if PR #31 addresses Issue #27, write the following.

| Where | Example |
| --- | --- |
| Commit subject | `fix: open the selected article on Enter (#27)` |
| PR description | `Refs #27` |

End each new commit subject with `(#N)`. Keep `Refs #N` in the PR description. Omit both references for exempt work. Qualify cross-repository references only where visibility permits.

Check commit messages and the PR body for automatic closure keywords. Use `Closes #N` in the PR description only if policy permits it, closure is authorised and merging satisfies every closure condition. Keep the commit suffix unchanged.

## Draft a self-contained explanation

Prefer `## Summary` for the user impact, agreed scope and any required Issue link, `## Changes` for the important implementation choices and `## Verification` for actual checks, environments and gaps. Add `## Risks and rollback` when compatibility, data or deployment makes recovery relevant. Link directly to supporting evidence. Include outstanding work in the PR, especially where no Issue is required. For a small change combine related facts once.

### Example with pending deployment

Title — Keep keyboard and pointer search results in sync

```markdown
## Summary
Pressing Enter now opens the highlighted article. Refs #27.

## Changes
Keyboard selection uses the same article URL as a pointer click.

## Verification
The regression test failed on the previous revision and passed locally after the fix.
The preview still needs a keyboard check.
```

Avoid “Fixes everything. Closes #27.” It conceals the remaining preview check. For a staged rollout, name the affected population, stop condition, last known good revision and recovery check where known. Never lift facts from an example into a real record.

## Create, update and reconcile

Before an authorised push, verify outgoing commits locally against the required GPG identity and check downstream effects. Use the verified remote, an explicit branch refspec and `--no-follow-tags`. For authorised PR creation, specify the pushed `headSpec` so the CLI need not push or fork. Use the branch name or the confirmed `owner:branch` for a supported fork. Use the verified assignment and labels from the shared workflow. Repeat label flags where necessary. For an authorised GitHub Draft PR, add `--draft` to the same command and verify `isDraft` is true. Leave it in draft until a transition is authorised.

```sh
gh pr create -R "$repo" --base "$base" --head "$headSpec" --title "$title" \
  --body-file "$file" --assignee "$assignee" --label "$label"
```

For an authorised edit to an existing PR, use `gh pr edit "$pr" -R "$repo"` with only the required options, such as `--body-file`, `--add-assignee` and `--add-label`. Preserve unrelated fields. Reconcile partial creation before trying another write.

Compare the saved title, applicable Issue reference, assignee logins and labels with the target. Verify the base and head, draft status, current approvals and applicable checks using the view above and `gh pr checks "$pr" -R "$repo" --required`. A draft cannot proceed to integration. An empty rollup cannot establish acceptance. Recheck the reviewed diff and checks after any head or base change. Report stale reviews, pending checks or mismatches before integration.

## Before integration

Confirm the authorised merge method, target, signed revision, reviews, checks and acceptance gates. Inspect branch and merge triggers before acting. If a merge would deploy to production or publish a version, match those effects to existing approvals for the exact targets. Stop before the merge if coverage or effects are uncertain. Keep local signing and verification requirements even when the hosting service offers a merge button.

## Verify integration

Read the PR again. Require `MERGED`, a recorded `mergedAt`, the intended base, the reviewed `headRefOid` and a resolved `mergeCommit.oid`. A closed PR or a missing branch alone proves nothing. Compare the signed result with the repository’s merge method. A fast-forward retains the reviewed head. For a merge commit check its parents. For an approved squash or rebase also verify the integrated changes against the reviewed diff.

Set `merged` to the recorded merge SHA and `tip` to the target SHA from `gh api "repos/$repo/git/ref/heads/$base" --jq .object.sha`. Use available local history. Only when local updates are authorised, fetch missing history with `git fetch --no-tags` from the verified remote. If the target has advanced, use `git merge-base --is-ancestor "$merged" "$tip"` and verify the intended result still holds. Honour stricter exact-tip gates. If any evidence is missing or inconsistent, report the gap and defer closure and cleanup.

A verification-only request ends with the verified revision, outcome and gaps. Leave records and branches untouched.

## Follow-up actions

Only update or close an applicable [linked Issue](issues.md#record-progress-or-close) when the action is authorised and its conditions are met. Check cleanup authority separately. For authorised cleanup, check whether the host already removed the source branch. Confirm current branch tips, worktrees, dependent PRs and full integration. Preserve changed, active, protected or uncertain branches.
