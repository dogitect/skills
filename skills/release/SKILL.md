---
name: release
description: Plan a versioned software delivery, recommend a version, prepare, edit or review GitHub Releases and Release Notes, or verify a signed release and production readiness. Skip ordinary commits, Issue and PR text, articles about releases, and deployments without versioned delivery.
license: MIT
---

# Release

Apply **Releases**, **Delivery**, **GitHub and Git** and **Work records** in the global AGENTS.md. Follow the repository's approved workflow for packaging, automation and deployment. Identify the requested result, repository, release line, accepted revision, available evidence and authorised stage.

For [Release Notes](references/notes.md), use the evidence for that version. For a published release, identify its ID and range and use [existing release checks](references/delivery.md#existing-release-or-historical-copy). Skip new version selection. Private drafts and read-only reviews end with copy or findings.

## Determine the range for a new delivery

1. Read the contributor guide and workflow triggers. Map the effects of each branch, tag and manual action, including indirect publishing or deployment.
2. Compare `gh release list -R "$repo"`, `gh api --paginate "repos/$repo/tags"`, pending versions and local history. Find the preceding accepted release on the same line. Check additional pages and concurrent claims before choosing an unused version.
3. Compare the actual diff, commits and associated PRs with the accepted batch. Identify compatibility changes and the current channel. Apply the global version policy. Report uncertainty, excluded work and any missing approval.
4. For planning alone, stop at the requested recommendation or readiness report. When notes are in scope, use the writing guide above. Keep unverified claims outside the copy.

## Check a delivery

For delivery preparation, inventory required checks, signature identities, environments, recovery steps and unresolved gates. For delivery verification, use the [tag and publication checks](references/delivery.md#new-delivery) for the requested stages. A check alone calls for evidence, without creating a tag or starting a run.

After an authorised delivery or edit, reconcile the result with the corresponding Issue within the agreed scope using the `issues` workflow. Report verified version, revision, publication, deployment and outstanding checks separately. On partial failure, inspect completed jobs and existing artefacts before any retry. Stop on conflicting immutable content, revision drift or a newer release.
