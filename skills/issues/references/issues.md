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
- `## Delivery and verification` — start with what remains to check. Replace plans with verified results and direct evidence as work progresses. Add risks, dependencies or recovery only where material.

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

When authorised, update the delivery section. Use `gh issue comment "$number" -R "$repo" --body-file "$update"` for a material decision or evidence that merits a dated entry. Link the PR, commits and Release as applicable. Distinguish local checks, integration, distribution and production. Preserve historical digests. Verify the result after each write before taking another action.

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
