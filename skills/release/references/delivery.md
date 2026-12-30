# Tag and publication checks

## Read-only checks

Choose only the checks relevant to the request. Use the verified repository, `tag` and accepted full `sha`. Confirm the local remote maps to the intended host and repository. Treat missing objects, inaccessible fields and incomplete evidence as gaps. Verification ends with findings. Leave all refs, jobs, Releases and records untouched.

### Commit and tag

- Verify the accepted commit with `git verify-commit "$sha"`. Compare the signing fingerprint with the configured GPG identity and check project signing requirements. For a historical release, use the expected signer for that version.
- Verify the annotated tag with `git verify-tag "$tag"` and check the signer and annotation. Record the tag object with `git rev-parse "refs/tags/$tag"`. Compare `git rev-parse "$tag^{commit}"` with the accepted SHA.
- Read `gh api "repos/$repo/git/ref/tags/$tag"`. Require a tag object and match its ID to the locally verified object. Use that ID as `object` in `gh api "repos/$repo/git/tags/$object"`. Require the expected commit and compare its ID with the local peeled SHA. A matching name or a Release's target branch alone cannot establish identity.

### Published record and outputs

Use the verified `databaseId` from the first query as `id` for the second.

```sh
gh release view "$tag" -R "$repo" --json databaseId,name,body,tagName,targetCommitish,publishedAt,isDraft,isPrerelease,assets
gh api "repos/$repo/releases/$id"
```

Compare the saved text, dates, target, status, assets and delivery evidence against that version's range and contemporary records. Check Latest independently with `gh api "repos/$repo/releases/latest"`. Distinguish a repository without a stable release from an access failure. Preserve historical archive digests in the associated evidence.

For automation, match the run to the event, tag and commit. Inspect `gh run view "$run" -R "$repo"` for jobs and outputs. Verify GitHub assets, independent registry artefacts, provenance and distribution tags against project requirements. For web-only deliveries under a source-only policy, expect just GitHub source archives. When deployment is in scope, compare the served revision and observed behaviour with the intended build using permitted checks.

## Before an authorised delivery

1. Match explicit approval to the repository, exact version, channel and accepted full SHA. Resolve clear details from context and reuse valid approval. A moved branch cannot change the approved commit. Stop on drift or ambiguity and resolve changed targets or effects before proceeding.
2. Check version declarations, package pins and release inputs. Verify the accepted commit and outgoing signatures locally. Confirm required CI, reviews, acceptance, environment, recovery and signing prerequisites. Stop on failed checks or required hardware key or PIN interaction.
3. Inspect the workflow at that revision and the effective triggers before any action. List what each branch, tag, dispatch or Release event would publish or deploy. Include registry channels, changes to the default install version, GitHub Latest, sites and production targets in the approval summary. Confirm authority for every inseparable effect. Stop before an uncovered or uncertain trigger.
4. Identify one authorised publisher. For automatic publication, inspect the workflow before the tag push or any earlier trigger. Confirm it compares the remote annotated tag object and peeled commit with the verified object and accepted SHA **before publication**. A mismatch must block every publication path. If this cannot be established, stop before the trigger. For manual publication, confirm that no automated publisher will start.
5. Check local refs, pending jobs, existing Releases and packages. Use `gh api "repos/$repo/git/matching-refs/tags/$tag"` and match the exact ref, excluding prefix matches. Reconcile an existing or uncertain result before writing. Never replace a tag or recreate a Release.

## Authorised actions

Use only the stages covered by approval. Recheck the target, existing state, authority and effects before each write. One stage grants no authority for the next. Stop if signing or verification fails. Never fall back to an unsigned or server-created object.

- **Create the signed tag.** Require the explicit version approval above. Resolve the method and annotation from the project. Use the required message verbatim, including any PR reference. Where no special format or helper applies, use `git tag -s "$tag" "$sha" -m "$tag"` with the required local GPG key. Verify the signer, tag object and peeled commit locally before any push.
- **Push the tag.** Recheck the exact remote ref and automation safeguards first. Use the approved push helper where specified. Otherwise push only the verified tag object with an explicit refspec and `--no-follow-tags`. Check the remote object and peeled commit using the [commit and tag checks](#commit-and-tag).
- **Automated publication.** If the push started the publisher, inspect the matching run. Start a separate job only when it is the approved trigger and no publisher is active or uncertain. Verify the checks ran before publication.
- **Manual publication.** Use only when this is the agreed publishing path. Require a matching verified remote object and peeled SHA. Use `gh release create "$tag" -R "$repo" --verify-tag --title "$tag" --notes-file "$notes"` with the confirmed channel flags. Add `--prerelease --latest=false` for Alpha or Beta. Reserve Latest for accepted Stable. Check package channels separately.

## Reconcile the result

Read back the [published record and outputs](#published-record-and-outputs). On a timeout or partial failure, inspect the exact local and remote tags, matching runs, completed jobs, Release, assets, packages and deployment state before any retry. Stop on conflicting immutable content, revision drift, a newer release or an active or uncertain publisher. Retry only a missing, safe and authorised step. Never retag, bump the version or publish manually to work around an uncertain result.

## Edit published wording

Use the read-only checks first. Save the original text and metadata privately. Identify the Release by ID, its signed tag object, commit and original target. Check the wording against that version's own evidence. Inspect edit triggers and stop before any unapproved side effect.

For an authorised edit, re-read `gh api "repos/$repo/releases/$id"` and confirm nothing has drifted. Use `gh api --method PATCH "repos/$repo/releases/$id" --input "$payload"` with a reviewed JSON object containing only the requested `name` or `body` fields. Never retag, recreate, advance the version or deploy for wording alone.

Read back by the same ID. Verify the signed tag and commit locally again against the expected signers. Compare the requested text and all protected values with the snapshot, including the ID, tag object, commit, target, publication and creation dates, status, Latest designation and asset identities. Distinguish the service's edit timestamp from the publication date. If any protected value differs, stop and report the discrepancy before further action.
