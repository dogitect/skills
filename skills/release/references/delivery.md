# Tag and publication checks

## New delivery

Work from the verified repository, `tag` and full accepted `sha`. Confirm the local remote maps to the intended host and repository. Check any version declarations, package pins and release input expected by the project. Inspect the workflow at this exact revision before triggering it.

1. Verify the accepted commit with `git verify-commit "$sha"` and compare the signing fingerprint with the configured identity. Check the outgoing range under the global signing rules. Validate the deployment target, required approvals, CI and recovery evidence.
2. At the authorised tagging stage, resolve the annotation and signing method from the project. Use the required message verbatim, including any PR reference. Where no special format or helper applies, a new tag can use `git tag -s "$tag" "$sha" -m "$tag"`. Verify with `git verify-tag "$tag"`, check the signer and compare `git rev-parse "$tag^{commit}"` with the accepted SHA. Record the annotated object from `git rev-parse "refs/tags/$tag"`.
3. Use the project's approved push helper where specified. Otherwise use an explicit refspec with `--no-follow-tags` for the authorised tag object alone. Before pushing, check for an exact match in `gh api "repos/$repo/git/matching-refs/tags/$tag"`. Reconcile any existing object or uncertain result before proceeding. Compare `gh api "repos/$repo/git/ref/tags/$tag"` against the local tag object and require an annotated tag. Read `gh api "repos/$repo/git/tags/$object"` with that verified object ID. Check the target commit against the local peeled SHA. Use local Git and GPG for signature verification.
4. For an automated release, inspect the matching run with `gh run view "$run" -R "$repo"` and reconcile its revision, jobs and outputs. For manual publication use `gh release create "$tag" -R "$repo" --verify-tag --title "$tag" --notes-file "$notes"` with the flags for the confirmed channel. Add `--prerelease --latest=false` for a pre-release. Check Latest separately when relevant.
5. Read back the release using the query below. Verify GitHub assets and any independent registry artefacts, provenance and distribution tags required by the project. Compare deployed behaviour and served revision with the intended build when deployment is in scope. Keep package channels distinct from GitHub's Latest designation.

## Existing release or historical copy

```sh
gh release view "$tag" -R "$repo" --json databaseId,name,body,tagName,targetCommitish,publishedAt,isDraft,isPrerelease,assets
```

For verification, compare the saved release, remote tag object and peeled commit with the accepted revision and delivery evidence using the read checks above. Report gaps without repeating publication. For a wording change, save the original text and metadata privately before editing. Resolve the release ID and original tag object and commit. Before and after the edit, verify the same signed tag and commit locally with `git verify-tag` and `git verify-commit` against their expected signers. Compare the Latest release ID from `gh api "repos/$repo/releases/latest"` where applicable. Distinguish a repository without a stable release from an access failure. Verify that version's facts from its own range and contemporary records. Preserve historical archive digests in the associated evidence. Inspect workflow triggers and stop if editing could cause an unapproved side effect.

Re-read by ID with `gh api "repos/$repo/releases/$id"`. Confirm nothing has drifted. For an authorised copy edit use `gh api --method PATCH "repos/$repo/releases/$id" --input "$payload"` with a reviewed JSON object containing only the requested `name` or `body` fields. Do not send other fields. Read back by ID and compare text, publication and creation dates, status, Latest designation, tag object, commit, target and asset identities with the snapshot. Distinguish the service's edit timestamp from the publication date. If any protected value differs, stop and report the discrepancy before further action.
