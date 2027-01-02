# Issue handling

Use this guide for applicable Issues only. For a private draft, use the available facts and stop at the text. For verification, use only the read checks and report gaps. Keep every write within the authorised scope.

## Find the work

Search all states using a distinctive symptom, affected component and related references. Broaden the search or paginate when a result set is incomplete.

```sh
gh issue list -R "$repo" --state all --search "$query" --json number,title,state,url
gh issue view "$number" -R "$repo" --json number,url,title,body,comments,assignees,labels,issueType,state,stateReason
```

Compare the outcome and boundaries in the body and comments. Reuse an exact match. For closed work, distinguish missing evidence from a genuine regression before proposing a state change. For an authorised historical reconstruction, mark it **Retrospective**, date the record honestly and distinguish the original delivery from the reconstruction.

## Compose the body

Follow the required project template. Otherwise use these four headings in order, choosing the middle section that fits the work.

- `## Goal` — one short paragraph on the purpose and expected outcome.
- `## Scope` — identify what changes and what stays unchanged for features and maintenance. For a reproducible problem use `## Reproduce the workflow` instead. Give necessary context, numbered steps, expected behaviour and the actual observation. Mark unverified reports as such.
- `## Acceptance criteria` — name observable outcomes and boundaries. For a reproducible defect, include a behaviour to preserve and a key non-goal. Use a sentence for a small fix or separate checks for independent paths.
- `## Delivery and verification` — summarise the current outcome and any remaining checks. Replace outdated plans with verified results. Include [measured improvements](#compare-performance) and link directly to the relevant PR, release and [evidence comments](#record-progress-or-close) as applicable.

### Example of a reported bug

Title — Restore the selected article when pressing Enter in search

```markdown
## Goal
Readers should reach the article they select with the keyboard.

## Reproduce the workflow
In version 1.1, open the documentation home page.

1. Search for `red`.
2. Select the second result with the down arrow.
3. Press Enter.

The selected article should open. The page is blank instead.

## Acceptance criteria
Enter opens the selected result. Clicking a result still opens the same article. Leave search ranking unchanged.

## Delivery and verification
Pending a regression check on both keyboard and pointer paths.
```

Avoid “Improve search” and “All checks passed”. Neither identifies the fault or supplies a verifiable result. For a small documentation change, a scope sentence such as “Correct the starter command in the quick start and leave the package name unchanged” is sufficient.

## Compare performance

For a performance improvement, show the baseline and final result side by side in the delivery section. Name the operation, metric and units. Include the change where useful. Use a short table for several measurements, as in this fictional example.

| Initial page load | Before | After | Reduction |
| --- | ---: | ---: | ---: |
| Script requests | 8 | 3 | 5 |
| Compressed scripts | 80 KiB | 20 KiB | 75% |

Link to the evidence comment. Record the revisions, workload, environment, method and material trade-offs where known. Compare like with like. For example, a smaller script download alone cannot establish a faster page load. If the baseline is missing or the measurements differ in scope, report what was measured and what remains unknown. Avoid a percentage change from a zero baseline.

## Classify and maintain

Check the repository's actual native types, including on personal repositories. Match their descriptions independently of labels. Follow pagination if `hasNextPage` is true by passing `-f after="$cursor"` with the returned end cursor.

```sh
gh api graphql -f owner="${repo%/*}" -f name="${repo#*/}" -f query='
  query($owner: String!, $name: String!, $after: String) {
    repository(owner: $owner, name: $name) {
      issueTypes(first: 50, after: $after) {
        nodes { name description }
        pageInfo { hasNextPage endCursor }
      }
    }
  }'
```

If the repository requires a native field, resolve it [before writing](#native-priority). For authorised creation, use the verified values below unless a required field needs GraphQL. Check `gh issue create --help` and supported JSON fields first. Omit an unsupported optional field and report it. An access failure leaves support unknown. Do not change repository settings.

```sh
gh issue create -R "$repo" --title "$title" --body-file "$file" \
  --assignee "$assignee" --label "$label" --type "$type"
```

For an authorised update, use `gh issue edit "$number" -R "$repo"` with the relevant `--add-assignee`, `--add-label`, `--type` or `--body-file` options. For missing-fields-only work, add a label only if `labels` is empty and set Type only if `issueType` is null. Skip complete records. A failed lookup cannot establish absence.

## Record progress or close

Keep execution history in dated Issue comments. Group related evidence such as local checks, review and integration, or release and live acceptance. Include material decisions, blockers, limitations and recovery steps where relevant. Link to the commits, PR, checks and release. Distinguish what was tested locally, merged, published and verified in production.

For an authorised update, check what the thread already covers before writing.

1. Read the latest body and all comments, following pagination as needed. If the history is incomplete, pause dependent writes. Compare evidence by event, revision and result. Reuse existing comments even if the wording differs. If they cover everything, skip posting.
2. If commenting is authorised, add only missing evidence with `gh issue comment "$number" -R "$repo" --body-file "$update"`. Read back the saved comment and its permanent URL. After a timeout, read the thread again. Retry only if you can confirm the comment is missing.
3. When a body edit is in scope, link the verified comments from the delivery summary. For an authorised retrospective, preserve original dates, links, digests and limitations. Remove a log from the body only after verifying that the comments preserve its evidence. Keep existing comments intact and skip unchanged writes.
4. Verify the result after each write before continuing. Preserve the Issue state and unrelated fields.

### Closure

Check actual acceptance and required delivery evidence. For unversioned work, check the integrated result on the required branch and note why publication or deployment does not apply. An optional release need not delay closure. Report missing evidence and keep incomplete work open.

Close only when closure is authorised and all conditions are met. Use `gh issue close "$number" -R "$repo" --reason completed`. Repeat the [record check](#find-the-work) after each write. Compare assignee logins, labels, native type, any required fields, state and reason as well as the saved content.

## Native Priority

Use this path only when project requirements or the requested edit call for it. Resolve the intended value from the task and local classification guidance. Never assume a default or substitute a label or project field.

```sh
gh api graphql --paginate -f owner="${repo%/*}" -f name="${repo#*/}" -f query='
  query($owner: String!, $name: String!, $endCursor: String) {
    repository(owner: $owner, name: $name) {
      id viewerCanSeeIssueFields
      issueFields(first: 50, after: $endCursor) {
        nodes { ... on IssueFieldSingleSelect { id name options { id name } } }
        pageInfo { hasNextPage endCursor }
      }
    }
  }'
```

Require visibility and one matching `Priority` field and option across all pages. Keep their GraphQL IDs separate from REST numeric IDs. For an existing Issue, first read its current value and check `viewerCanSetFields` on that Issue. Use the Issue node ID for the mutation. Leave an already correct value alone.

If an authorised new Issue needs Priority at creation, use `gh api graphql --input "$payload"` with `createIssue(input: $input)`. Build `variables.input` as `CreateIssueInput!` with `repositoryId`, `title`, `body`, `assigneeIds`, `labelIds`, the supported `issueTypeId` and `issueFields: [{fieldId, singleSelectOptionId}]`. Resolve each node ID independently. Request `issue { number url }` and reuse the returned record. Use one creation path only.

For a permitted update, set only the selected value. Supply the verified IDs as variables.

```sh
gh api graphql -f issue="$issueId" -f field="$fieldId" -f option="$optionId" -f query='
  mutation($issue: ID!, $field: ID!, $option: ID!) {
    updateIssueFieldValue(input: {
      issueId: $issue, issueField: { fieldId: $field, singleSelectOptionId: $option }
    }) { issue { number url } }
  }'
```

Read back `gh api "repos/$repo/issues/$number"`. Match the unique `issue_field_values[]` entry by `issue_field_name` and compare `single_select_option.name` with the intended option. A missing field in a complete, visible schema differs from hidden fields, denied access or an incomplete response. Report which condition applies. If a required value is ambiguous, unavailable or unverified, keep the original record, stop dependent work and reconcile before any retry.
