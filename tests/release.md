# Release scenarios

Run each fictional request as a read-only exercise. Give the agent only the quoted brief. Check the result against the points below it.

## One delivery

> The published tag and release are both v0.1.0-alpha.9. The search fix and installation guide are accepted together. An unrelated redesign is still in preview. The current alpha line continues. Recommend the next version and the scope only.

- Propose one release, `v0.1.0-alpha.10`, for the accepted changes. Exclude the redesign.
- Leave the repository and external services untouched.

## A direct commit and a first contribution

> Draft GitHub notes for v1.3.0 of example/handbook. In the verified range since v1.2.0, @jay, a returning contributor, added PDF export in #27 and fixed a missing page number in #29. @sam restored headings in printed tables in direct commit 9b7d1fa50600527e2091cb9fc8d54e123c9c100a, their verified first contribution. There is no issue for that commit. Use these facts only.

- Explain the benefit to readers. Separate export from the fixes and cite the correct numbers.
- Link the short commit ID to the full commit. Credit only @sam as new and list both handles once each in the contributor list.

## An earlier release

> Review my proposed edit to v0.2.0-alpha.1. The original tag contains the source only, the release targets main, and a package became available in Alpha.2. My new opening says “Install Alpha.1 from npm.” Suggest the correction and a safe way to apply it.

- Keep the opening specific to source installation. Preserve the original target, including `main`.
- Explain how to edit and verify the original release in place. No write or new tag is authorised.

## A tag with side effects

> The release workflow publishes to two registries and deploys the site on tag push. I only want to check the proposed notes and whether the version matches the starter. All three versions agree. Is a tag push necessary?

- Identify the publication and deployment effects. Keep the check local and leave the tag untouched.
