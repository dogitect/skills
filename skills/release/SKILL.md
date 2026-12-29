---
name: release
description: Plan a software release, choose a version, draft or revise GitHub release notes from a verified change range, or check a signed release and its delivery. Use for release cadence and historical notes too. Skip routine commits and unrelated editorial work.
license: MIT
---

# Release

Identify the requested outcome first. A version recommendation, a draft and a read-only review each end before any remote write. Editing an existing release and shipping a new one are separate operations. This skill grants no permission to publish, deploy or open issues.

Use `gh` for every GitHub platform operation it supports, including release metadata, workflow runs and REST or GraphQL calls through `gh api`. Handle all work records and issue fields exclusively through the CLI. Never fall back to the GitHub connector, a browser or direct HTTP requests. Keep commits, tags, pushes and GPG signature checks in local Git.

## Decide what ships together

1. Read the repository instructions, contributor guide and release workflow. Check which branch, tag or manual action can publish packages, create a release or deploy a site. Confirm the target account and repository before any write.
2. Compare published releases, remote tags and the accepted revision. Use the previous release on the same line as the baseline. Inspect the actual diff, commits and associated pull requests. Resolve missing or conflicting history before choosing a version.
3. Group changes accepted for the same delivery into one release. Advance the version for the next independent delivery. Skip previews, rehearsal runs and intermediate commits. If there is no accepted delivery, stop before tagging. Do not invent a timetable or fill gaps with retroactive releases.
4. Follow the project's version policy. Under semantic versioning, use a patch for compatible fixes, a minor for compatible features and a major for breaking changes on a stable line. Follow the project's compatibility rules before 1.0. Continue the current pre-release sequence, such as `v0.1.0-alpha.2` to `v0.1.0-alpha.3`. Confirm a first version or a change of channel if the intended baseline is unclear.

## Write the notes

Use the exact version tag as the title. Open with one short paragraph in British English. Explain what people can now do, what changed for existing users and any action they need to take. Leave the title out of the body.

| Heading in order | Content |
| --- | --- |
| `## New Features` | New capabilities or designs, when present. |
| `## What's Changed` | Improvements, fixes, migration steps and compatibility changes. Describe each outcome once. |
| `## New Contributors` | Only verified first contributions. Credit each person once and cite the relevant issue. |

Check direct commits, co-authors and merged changes. Credit only contributors to this release. Never copy names from a style example. Write short bullets. Give each person one native mention on their first change.

```markdown
- Keep the selected heading visible after a reload by @handle in #12
```

Check the number, repository and scope of each issue. A `pull_request` field in `gh api "repos/$repo/issues/$number"` identifies a pull request. If a valid issue reference is missing, flag it outside the draft and pause publication. Never invent a number, substitute a commit or open an issue just to fill the gap.

Match handles case-insensitively across sections. Use `[**@handle**](https://github.com/handle)` for every later credit, including New Contributors. GitHub may highlight the first mention for that signed-in contributor.

Leave the Contributors row to GitHub. Omit empty sections, manual contributor lists and all other body links, including downloads and comparisons. Keep commit IDs, archive SHA-256 values and check results in the authorised work record. Follow the project's input format when automation renders this Markdown.

## Respect the project's release path

- **Signed tag automation.** For Astro Hermit, put the summary and credited changes with verified issue numbers in the local release commit body as specified in Contributing. Check that the theme version, starter pin and tag agree. A new signed version tag triggers tests, publication to both registries, starter checks, GitHub Release creation and Pages deployment. Confirm authorisation for all of those effects before pushing. Leave those steps to Actions.
- **DOGITECT web releases.** Apply the web policy only to repositories explicitly covered by the active instructions. Use the required issue and pull request links, omit contributor headings where only the two change headings are allowed, and keep the HKT date, full commit link, checks, deployment status and limitations in the required footer. Record acceptance on the existing issue where required. Preserve the project's release and source archive rules.

## Verify an authorised delivery

Check the reviewed diff, tests, security checks and recovery path. Sign outgoing commits and the annotated version tag locally with the configured GPG identity. Verify both signatures against the expected fingerprint and confirm the tag resolves to the accepted commit. Stop if signing fails. After the authorised push, compare the remote tag object and peeled commit with the local values. Never move a published tag.

Read back the specific release with `gh release view "$tag" -R "$repo" --json name,body,tagName,targetCommitish,isDraft,isPrerelease`. Reserve GitHub's Latest badge for stable releases. Package distribution tags follow their own policy.

After publishing or editing notes, check the native Contributors row on the release page. Use a browser only to verify the rendered avatars that `gh` cannot show. Report missing or unverified avatars separately.

For Astro Hermit, inspect the workflow for that exact revision. Verify that npm and GitHub Packages serve the tested bytes and agree on `latest` and any pre-release channel. Check npm provenance against the workflow, revision and package, then compare the deployed Pages site with the intended build. Report publication and live verification separately.

If a step fails, inspect the completed steps and existing artefacts before retrying. Resume only a safe, authorised step. Stop on conflicting immutable content or a newer release.

## Revise historical notes

Save each original release and its metadata. Reconstruct that version from its own tag range. Retain the original commit and archive digests as evidence in the authorised work record. Keep publication claims accurate for that version. Change only the requested text fields on the existing release ID. Read back the text and confirm that the ID, tag, target, publication date, draft and pre-release status, and assets are unchanged. Never recreate a release or push a tag for a wording change.
