---
name: release
description: Plan a versioned software delivery, recommend a version, prepare, edit or review GitHub Releases and Release Notes, or verify a signed release and production readiness. Skip ordinary commits, Issue and PR text, articles about releases, and deployments without versioned delivery.
license: MIT
---

# Release

Apply the global **Releases**, **Delivery**, **GitHub and Git** and **Work records** instructions and the approved project workflow. Identify the requested result, repository, release line, evidence and authorised stage. For live checks, confirm the host, account, access and support for the required system `gh` commands and fields. Report missing access, tools or required skills and pause dependent steps.

## Choose the requested action

- **Plan or draft.** Use the range below for new work. For [Release Notes](references/notes.md), use evidence from the requested version. For offline work rely only on supplied facts. Return the proposal, readiness assessment or private copy and flag gaps separately.
- **Verify.** Use only the [read-only checks](references/delivery.md#read-only-checks) for the requested stages. Planning, drafting and verification end without signing, pushing, starting jobs, publishing or updating records.
- **Edit published wording.** Identify the existing ID and range. Use the [in-place edit](references/delivery.md#edit-published-wording) only with authority for that edit. Skip version selection.
- **Deliver a specific version.** Match explicit publication approval to the repository, exact version, channel and accepted full commit SHA before creating even a local release tag. Check [approval and automation](references/delivery.md#before-an-authorised-delivery) before each trigger. Limit execution to covered actions.

## Determine the range for a new delivery

1. Read the contributor guide and workflow triggers. Map the effects of each branch, tag and manual action, including indirect publishing or deployment.
2. Compare `gh release list -R "$repo"`, `gh api --paginate "repos/$repo/tags"`, pending versions and local history. Find the preceding accepted release on the same line. Check additional pages and concurrent claims before choosing an unused version.
3. Compare the actual diff, commits and associated PRs with the accepted batch. Identify compatibility changes and the current channel. Apply the applicable version policy, including local pre-1.0 rules, channel acceptance and sequence numbers. If the baseline is uncertain, propose a version and wait for confirmation. Report uncertainty, excluded work and any missing approval.
4. For a readiness assessment, list required checks, signature identities, environments, recovery steps and unresolved gates. A version in a plan or an accepted deployment supplies no publication approval.

## Report the result

Separate the verified version, revision, publication, distribution, deployment and outstanding checks. After an authorised delivery or edit, use `issues` to update a required Issue only if that write is authorised. For exempt work, use the handover or an authorised PR update. Skip Issue tracking. On partial failure, [reconcile the publisher](references/delivery.md#reconcile-the-result) before any retry.
