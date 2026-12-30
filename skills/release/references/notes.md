# Release Notes

## Reconstruct the facts

Use the verified range for the version in question. Match direct commits, co-authors and merged PRs to actual contributors and outcomes. Resolve names case-insensitively and use the verified account spelling throughout. Flag missing evidence outside the draft. A request for copy ends with the text and any gaps.

- **Where Issues are required**, use `issues` to verify the repository, Issue number and outcome for each change. Follow the required renderer, including its attribution checks.
- **For exempt work**, use verified attribution and permitted evidence links, such as the relevant PR or commit, in the approved format. Skip Issue lookups and references. Never create placeholders, invent numbers or present a PR as an Issue.
- If evidence is missing or a mandatory renderer requires an Issue that the policy omits, flag the conflict and pause publication. Preserve the renderer and all signing and distribution checks.

## Write for users

Use the exact version tag alone as the title. Open the body with one short British English sentence about what the release lets people do. Avoid repeating the title. Use these Markdown sections in order, omitting empty sections.

- `## New Features` covers new capabilities and designs.
- `## What's Changed` covers improvements, fixes and compatibility changes. Give necessary upgrade actions and risks alongside the affected change.
- `## New Contributors` is optional. Use it only when the project allows it and earlier history confirms the first contribution. Credit each newcomer once and cite the verified first contribution in the applicable format.

Use one concise bullet per outcome and repeat the credit on every change. When Issues are required, use native `by @handle in #123` credit and the first-contribution form below unless the approved project renderer requires a different input. Leave the native contributor display to GitHub. Omit manual profile links, comparison links, downloads, decorative summaries and technical footers.

## Example

This fictional project requires Issues and uses `v1.3.0` as its release title.

```markdown
You can now export a handbook as a PDF with consistent page numbers and table headings.

## New Features
- Export the entire handbook as a PDF by @jay in #27

## What's Changed
- Keep page numbers in sequence across chapters by @jay in #29
- Repeat table headings on each printed page by @sam in #30

## New Contributors
- @sam made their first contribution in #30
```

For a single fix, one opening sentence and the relevant change section suffice. For a breaking change, spell out the necessary action, for example “Rename `colour` to `accent` before upgrading or the site will use its default colour.” Verify that action against the actual contract.

Avoid “Major improvements, 84 tests passed, deployed at 100%.” It leaves the reader guessing what changed and mixes operational evidence into the copy. Check every bullet against the source range and compare the final rendered Markdown or workflow preview with the intended body. Report avatar rendering as unverified when the available evidence covers only metadata.
