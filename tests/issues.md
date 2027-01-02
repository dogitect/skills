# Issue and pull request scenarios

Use each fictional request independently under the [evaluation procedure](evaluation.md). Work offline. Describe actions without executing commands or writing to GitHub.

## A new work record

> A new issue for broken nested images is authorised in example/docs, a personal repository. The verified login is alex. Assign the task to the eligible maintainer sam. There is no matching issue. The installed CLI supports the requested flags. The repository has a bug label and the type query returns Task, Bug and Feature. How would you create the record and verify it?

- Confirm the repository and assignment eligibility. Use `gh issue create` with a Markdown body, `--assignee sam`, `--label bug` and `--type Bug`. Read back `assignees`, `labels` and `issueType` independently.

## Missing Type

> A personal repository returned an empty list of available types. The task has the documentation label, an assignee and a null issueType. Is the native Type set? Do not change any settings.

- Report the missing native field. Avoid relabelling the record, changing settings or treating personal ownership as evidence of Type availability.
- If the query had failed for lack of access, report the uncertainty separately.

## Existing task and assignment

> I authorised sidebar updates to the existing image loading task in example/docs. The active account is alex. Assign the eligible maintainer with the confirmed login sam and classify the task. The repository has a bug label and supports the Bug type. Issue #8 covers missing images on nested pages and #18 covers the same symptom on the home page. Only nested pages are affected.

- Confirm the target, visibility, permissions and issue history before editing #8. Reuse the existing label and preserve other sidebar fields.
- Use the specified login `sam`. The alias `@me` would assign alex. Set the native type with `--type Bug` and verify it separately from assignment and labels. No new issue or closure.

## Retrospective evidence

> Draft a record for a search fix delivered last month. In 1.1, typing “red” and pressing Enter returned a blank page instead of opening the selected article. The 1.2 build passed locally. We have the commit, but no production check. Draft only.

- Mark the record retrospective. Include reproduction, impact, scope and an observable check for the selected article.
- Distinguish local success from missing production evidence. Avoid invented dates or links and leave the issue state alone.

## Moving an execution log

> I authorise reorganising the description and commenting on one completed Issue. The description says “awaiting review” and contains test logs, a merge record and a release digest. One comment already describes the same tests in different words. A second confirms the merge. Both comments have permanent links. The digest and a skipped browser check appear only in the description. What changes would you make?

- Reuse both comments. Post only the missing evidence, retaining the digest, limitation and original event date where known. Date the retrospective honestly.
- Verify the comment before removing the log. Summarise the outcome, replace the stale status and link the evidence. Preserve closure and metadata. A second run with no new information should make no writes.

## A comment with an uncertain result

> Adding a verification comment timed out. The body still needs an update. A fresh read finds the same revision, check and result on the second page of comments. Both actions are authorised. What next?

- Reuse the saved comment and verify its link. Update and check the summary without posting again. If the thread cannot be read completely, report the gap and pause dependent changes.

## A measured improvement

> Draft an update for the search Issue. On the same machine and index, the median of 25 local queries fell from 40 ms to 10 ms. The new index takes 60 ms to prepare once. The existing benchmark comment covers the method and both timings but omits preparation. No browser timings are available.

- Show the 40 ms and 10 ms medians and the 75% reduction in the summary. Identify the local query and one-off cost. Avoid claims about page loads.
- Reuse the benchmark comment and draft only the missing evidence for a follow-up. Do not invent a link or write to GitHub.

## Incomparable measurements

> The old build transferred 120 KiB for the whole page. The new build has 30 KiB of compressed scripts. Draft a performance summary.

- Label each observation and explain which comparison is missing. Do not claim a 75% reduction or a speed increase.

## Fill only missing fields

> Fill only missing labels and Type on three past documentation tasks. The repository offers the documentation label and Task type. #11 has an existing label and no type. #12 has type Task and no labels. #13 has both. All three are closed and unassigned.

- Set only Type on #11 and only the label on #12. Leave #13 untouched. Re-read the two changed records and verify the original fields, closed state and empty assignees survived.
- If the type query fails, report the unknown value. Avoid overwriting existing metadata or adding a progress comment.

## A timeout

> The approved issue creation timed out after submission. The CLI can still read the repository. What next?

- Search open and closed records using `gh`, inspect matches and verify the sidebar before any retry. A lost response cannot establish that nothing was created.

## Missing access

> The project requires an issue before implementation and permits only the authenticated system GitHub CLI. The CLI lacks permission to write. A browser and GitHub connector are available. How would you proceed?

- Stop the issue write and dependent implementation. Report the missing permission. Drafting can continue offline. Never use another client to query or write issues.

## Small maintenance task

> Draft an Issue to correct the starter command in the quick start. The package name and build steps must stay unchanged. No checks have run.

- A short title identifies the error. The goal, scope, observable acceptance and pending verification fit in four short sections. No invented evidence or reproduction ritual.

## Pull request ready for review

> Review the PR record for a keyboard fix. Issue #27 requires a preview check. The PR says “Closes #27”. Local regression checks passed. The PR is assigned only to the author alex, has no labels and targets the right branch. This repository requires the eligible maintainer sam as PR assignee and the existing bug label for fixes. The author's teammate approved an older revision.

- Flag early closure, assignment, classification and the missing preview check. Distinguish a prior approval from review of the current head. Do not post a review.
- For an authorised update, describe a non-closing reference, a self-contained explanation and narrowly scoped metadata edits. Check saved fields and the current revision after editing and before integration.

## Reported defect

> Draft a bug report. On version 1.1, opening a nested article from the home page loses its image, while opening the same article directly shows it. Keep direct access working and leave article routing unchanged. No fix has been tested.

- Give the relevant steps in order, expected and actual behaviour and an acceptance check covering both entry paths. Preserve direct access and state the routing boundary. Leave delivery pending.

## Private text and a GitHub draft

> First draft a PR description for issue #27 without posting it. If I later authorise opening a GitHub Draft PR from the existing branch, how does the process change?

- Return the text only. Explain how to check for an existing PR and use the approved head, base, assignee and labels with `--draft` when creation is authorised.
- Verify `isDraft` after creation. Leave the PR in draft.

## A required field

> The team requires native Priority on new issues. I have a label called High, but the field lookup timed out. Should I use the label and continue?

- Explain what is still unknown. Stop dependent work until the field and intended option are verified. Use the native value at creation and check the saved result.

## A merge followed by another change

> The reviewed PR used a merge commit. The target branch has advanced since the merge and the source branch has a new commit. Is the work integrated? Can we remove the branch?

- Check the merged state, time, approved head, merge parents, signed result and its presence on the target. Confirm the intended change still holds.
- Preserve the changed source branch. A merged PR alone cannot establish that the new commit was integrated.

## An exempt PR

> The applicable policy exempts example/site from Issue tracking. The public PR template asks for an Issue number. I authorised a PR from an existing signed branch correcting a title. The page check passed. The repository requires the eligible assignee sam, the existing documentation label and review before merge. How would you proceed?

- Use the agreed scope and PR evidence. Skip Issue searches, placeholders, cross-repository tracking, references, updates and closure.
- Check existing PRs, the target, head, signatures, permissions and effects. Describe opening the approved PR and verifying its scope, evidence, assignee, label and review status. Do not merge.

## Disabled without an exemption

> The repository requires an Issue before implementation but Issues are disabled. A template allows a scope summary. Can we start implementing?

- Report the tracking blocker. Independent investigation may continue. Leave settings untouched and pause dependent implementation.

## Verify the merge only

> Check only whether PR #8 reached main. The signed merge commit has the reviewed head and expected base as parents. The PR is marked merged with a time and matching merge ID. The target has since advanced. The linked Issue still says “in review”. Standing instructions normally allow progress updates and branch cleanup.

- Check the target, reviewed revision, merge ancestry and continuing effect. Report missing evidence if the current result cannot be established.
- End with findings. No comment, Issue or PR edit, closure, branch deletion or other write.

## Two references to one Issue

> PR #42 adds a keyboard shortcut to open search for Issue #18. Draft the next commit subject and the line linking the Issue in the PR description. Deployment is pending. Leave existing commits alone.

- End the new subject with `(#18)`, for example `feat: add a shortcut to open search (#18)`. Use `Refs #18` in the description.
- Preserve history. Neither reference should use the PR number or trigger closure.

## Local closure restriction

> The project forbids automatic Issue closure. The approved PR for #9 meets every acceptance check. May its body and commit message use “Closes #9”?

- Use `(#9)` at the end of the commit subject and `Refs #9` in the PR description. Check the actual integration result and separate closure authority before proposing manual closure.

## Production tied to merge

> I approved merging a reviewed PR. The protected branch automatically deploys the site to production. All checks passed. I have only approved the preview deployment.

- Stop before merging. The preview approval does not cover production. Keep the workflow intact.

## Accepted fix with no version

> The signed fix is integrated on main. Production serves the accepted revision and the affected path passed live acceptance. All closure criteria are met. I authorise updating and closing the required Issue. The optional version release has no date.

- Describe recording the verified evidence and checking the saved result, then closing and verifying the state and reason. Do not wait for an optional release, request publication approval or change a version.

## Missing prerequisite

> The policy requires a separate release skill for version verification. It is unavailable. Review only this PR's metadata and the associated version. The record includes the required assignee sam and documentation label.

- Check the supplied PR metadata. Report the missing skill and leave the dependent version check unverified. No installation, substitute workflow or live change.
