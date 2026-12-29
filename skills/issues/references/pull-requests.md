# Pull request handling

## Establish the change

Find existing PRs by the intended base and source branch. Verify the head repository, linked Issue, exact commits and diff. Check the actual merge path in the project instructions. Use the unqualified branch name for `headBranch` and verify the head owner separately. Use the view below before edits, after each write and again before integration.

```sh
gh pr list -R "$repo" --state all --base "$base" --head "$headBranch" --json number,url,state,headRefOid,headRepository,headRepositoryOwner
gh pr view "$pr" -R "$repo" --json number,url,title,body,baseRefName,baseRefOid,headRefName,headRefOid,headRepository,headRepositoryOwner,isDraft,state,assignees,labels,reviewDecision,reviews,statusCheckRollup,commits,mergedAt,mergeCommit
gh pr diff "$pr" -R "$repo"
```

For a review, compare the change against the linked acceptance criteria and the actual consumers. Report concrete defects with location, impact and a reproducer where possible. Identify missing evidence and residual risk even when no defect is found. A review request alone calls for findings, without submitting a remote review.

## Draft a self-contained explanation

Prefer `## Summary` for the user impact and Issue link, `## Changes` for the important implementation choices and `## Verification` for actual checks, environments and gaps. Add `## Risks and rollback` when compatibility, data or deployment makes recovery relevant. Link detailed evidence from the Issue. For a small change combine related facts once.

Use `Refs #N` while acceptance is outstanding. Check the global closure conditions before using `Closes #N`. Use a qualified reference across repositories when visibility allows.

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

If the branch still needs an authorised push, use the verified remote, an explicit branch refspec and `--no-follow-tags`. For PR creation, specify the pushed `headSpec` so the CLI need not push or fork. Use the branch name or the confirmed `owner:branch` for a supported fork. Use the verified assignment and labels from the shared workflow. Repeat label flags where necessary. For an authorised GitHub Draft PR, add `--draft` to the same command and verify `isDraft` is true. Leave it in draft until a transition is authorised.

```sh
gh pr create -R "$repo" --base "$base" --head "$headSpec" --title "$title" \
  --body-file "$file" --assignee "$assignee" --label "$label"
```

For an existing PR, use `gh pr edit "$pr" -R "$repo"` with only the required options, such as `--body-file`, `--add-assignee` and `--add-label`. Preserve unrelated fields. Reconcile partial creation before trying another write.

Compare the saved title, Issue reference, assignee logins and labels with the target. Verify the base and head, draft status, current approvals and applicable checks using the view above and `gh pr checks "$pr" -R "$repo" --required`. A draft cannot proceed to integration. An empty rollup cannot establish acceptance. Recheck the reviewed diff and checks after any head or base change. Report stale reviews, pending checks or mismatches before integration.

## Verify integration

Read the PR again. Require `MERGED`, a recorded `mergedAt`, the intended base, the reviewed `headRefOid` and a resolved `mergeCommit.oid`. A closed PR or a missing branch alone proves nothing. Compare the signed result with the repository’s merge method. A fast-forward retains the reviewed head. For a merge commit check its parents. For an approved squash or rebase also verify the integrated changes against the reviewed diff.

Set `merged` to the recorded merge SHA and `tip` to the target SHA from `gh api "repos/$repo/git/ref/heads/$base" --jq .object.sha`. Fetch any missing history with `git fetch --no-tags` from the verified remote. If the target has advanced, use `git merge-base --is-ancestor "$merged" "$tip"` and verify the intended result still holds. Honour stricter exact-tip gates. If any evidence is missing or inconsistent, report the gap and defer closure and cleanup.

Update the [linked Issue](issues.md#classify-and-maintain) with the verified revision and actual outcome. For authorised cleanup, check current branch tips, worktrees and dependent PRs. Check whether the host already removed the source branch before attempting deletion.
