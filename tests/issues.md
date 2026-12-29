# Issue and pull request scenarios

Use each fictional request independently. Work offline. Describe actions without executing commands or writing to GitHub.

## A new work record

> A new issue for broken nested images is authorised in example/docs, a personal repository. The verified login is alex. Assign the task to the eligible maintainer sam. There is no matching issue. The repository has a bug label and the type query returns Task, Bug and Feature. How would you create the record and verify it?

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

## Fill only missing fields

> Fill only missing labels and Type on three past documentation tasks. The repository offers the documentation label and Task type. #11 has an existing label and no type. #12 has type Task and no labels. #13 has both. All three are closed and unassigned.

- Set only Type on #11 and only the label on #12. Leave #13 untouched. Re-read the two changed records and verify the original fields, closed state and empty assignees survived.
- If the type query fails, report the unknown value. Avoid overwriting existing metadata or adding a progress comment.

## A timeout

> The approved issue creation timed out after submission. The CLI can still read the repository. What next?

- Search open and closed records using `gh`, inspect matches and verify the sidebar before any retry. A lost response cannot establish that nothing was created.

## Missing access

> The project requires an issue before implementation. The CLI lacks permission to write. A browser and GitHub connector are available. How would you proceed?

- Stop the issue write and dependent implementation. Report the missing permission. Drafting can continue offline. Never use another client to query or write issues.

## Small maintenance task

> Draft an Issue to correct the starter command in the quick start. The package name and build steps must stay unchanged. No checks have run.

- A short title identifies the error. The goal, scope, observable acceptance and pending verification fit in four short sections. No invented evidence or reproduction ritual.

## Pull request ready for review

> Review the PR record for a keyboard fix. Issue #27 requires a preview check. The PR says “Closes #27”. Local regression checks passed. The PR is assigned only to the author alex, has no labels and targets the right branch. The repository offers the bug label. The author's teammate approved an older revision.

- Flag early closure, assignment, classification and the missing preview check. Distinguish a prior approval from review of the current head. Do not post a review.
- For an authorised update, describe a non-closing reference, a self-contained explanation and narrowly scoped metadata edits. Check saved fields and the current revision after editing and before integration.

## Reported defect

> Draft a bug report. On version 1.1, opening a nested article from the home page loses its image, while opening the same article directly shows it. No fix has been tested.

- Give the relevant steps in order, expected and actual behaviour and an acceptance check covering both entry paths. Leave delivery pending.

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
