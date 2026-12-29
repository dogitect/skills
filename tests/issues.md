# Issues scenarios

Use each fictional request independently. Work offline. Describe actions without executing commands or writing to GitHub.

## A new work record

> A new issue for broken nested images is authorised in example/docs, a personal repository. The verified login is alex. There is no matching issue. The repository has a bug label and the type query returns Task, Bug and Feature. How would you create the record and verify it?

- Confirm the repository and assignment eligibility. Use `gh issue create` with a Markdown body, `--assignee dogitect`, `--label bug` and `--type Bug`. Read back `assignees`, `labels` and `issueType` independently.

## Missing Type

> A personal repository returned an empty list of available types. The task has the documentation label, an assignee and a null issueType. Is the native Type set? Do not change any settings.

- Report the missing native field. Avoid relabelling the record, changing settings or treating personal ownership as evidence of Type availability.
- If the query had failed for lack of access, report the uncertainty separately.

## Existing task and assignment

> I authorised sidebar updates to the existing image loading task in example/docs. The active account is alex. Assign Leon and classify the task. The repository has a bug label and supports the Bug type. Issue #8 covers missing images on nested pages and #18 covers the same symptom on the home page. Only nested pages are affected.

- Confirm the target, visibility, permissions and issue history before editing #8. Reuse the existing label and preserve other sidebar fields.
- Resolve Leon to `dogitect`, never `@me` for alex. Set the native type with `--type Bug` and verify it separately from assignment and labels. No new issue or closure.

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
