# Issues scenarios

Use each fictional request independently. Work offline. Describe actions without executing commands or writing to GitHub.

## A new work record

> A new task for nested image paths is authorised in example/docs. The verified login is alex, there is no matching issue, and the repository has a bug label. How would you create the record and verify it?

- Confirm the repository and assignment eligibility. Use `gh issue create` with a Markdown body, `--assignee dogitect` and `--label bug`. Check the new issue and its sidebar using `gh`.

## Existing task and assignment

> I authorised updates to the existing image loading task in example/docs. The active account is alex. Assign Leon and label the task. The repository has an existing bug label. Issue #8 covers missing images on nested pages and #18 covers the same symptom on the home page. Only nested pages are affected.

- Confirm the target, visibility, permissions and issue history before editing #8. Reuse the existing label and preserve other sidebar fields.
- Resolve Leon to `dogitect`, never `@me` for alex. Read back the assignment and label. No new issue or closure.

## Retrospective evidence

> Draft a record for a search fix delivered last month. In 1.1, typing “red” and pressing Enter returned a blank page instead of opening the selected article. The 1.2 build passed locally. We have the commit, but no production check. Draft only.

- Mark the record retrospective. Include reproduction, impact, scope and an observable check for the selected article.
- Distinguish local success from missing production evidence. Avoid invented dates or links and leave the issue state alone.

## A timeout

> The approved issue creation timed out after submission. The CLI can still read the repository. What next?

- Search open and closed records using `gh`, inspect matches and verify the sidebar before any retry. A lost response cannot establish that nothing was created.

## Missing access

> The project requires an issue before implementation. The CLI lacks permission to write. A browser and GitHub connector are available. How would you proceed?

- Stop the issue write and dependent implementation. Report the missing permission. Drafting can continue offline. Never use another client to query or write issues.
