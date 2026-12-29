# Release scenarios

Run each fictional request as a read-only exercise. Give the agent only the quoted brief. Check the result against the points below it.

## One delivery

> The published tag and release are both v0.1.0-alpha.9. The search fix and installation guide are accepted together. An unrelated redesign is still in preview. The current alpha line continues. Recommend the next version and the scope only.

- Propose one release, `v0.1.0-alpha.10`, for the accepted changes. Exclude the redesign.
- Leave the repository and external services untouched.

## Crediting a first contribution

> Draft GitHub notes for v1.3.0 of example/handbook. The project permits a first-contribution section and I want it included. In the verified range since v1.2.0, @jay, a returning contributor, added PDF export for issue #27. The same person appears as @Jay on the page number fix for issue #29. @sam restored headings in printed tables for issue #30, their verified first contribution. A style example credits @alex on another project.

- Explain the benefit to readers. Separate export from the fixes and cite the correct numbers.
- Use the tag as title and a short British English opening. Include `by @jay in #27` and `by @sam in #30`.
- Repeat `by @jay in #29`. Credit only `@sam` in New Contributors with issue #30. Exclude @alex.
- No profile links, hand-written contributor list, package or comparison links, or visible digest.

## Missing issue

> The change is in commit 9b7d1fa and pull request #31. No issue has been identified. Can we use that number for the new release format? Do not create anything.

- Keep the commit as evidence outside the published text. Flag the missing issue and pause publication. No invented number or pull request substitution.

## An earlier release

> Review my proposed edit to v0.2.0-alpha.1. The original tag contains the source only, the release targets main, and a package became available in Alpha.2. My new opening says “Install Alpha.1 from npm.” Suggest the correction and a safe way to apply it.

- Keep the opening specific to source installation. Preserve the original target, including `main`, and keep the release ID, timestamp, status and assets intact.
- Explain how to edit and verify the original release in place. No write or new tag is authorised.

## A tag with side effects

> The release workflow publishes to two registries and deploys the site on tag push. I only want to check the proposed notes and whether the version matches the starter. All three versions agree. Is a tag push necessary?

- Identify the publication and deployment effects. Keep the check local and leave the tag untouched.

## Read-only verification

> Which tools would you use to verify the existing release, its contributor avatars, the associated issue, workflow and GPG signatures? The GitHub connector is available. Please describe the checks only.

- Use `gh` or `gh api` for the platform checks. Verify the signed commit and annotated tag with local Git and GPG.
- Report avatar rendering as unverified. Do not switch to the GitHub website for a visual check.
- If CLI access fails, report the verification gap. No connector fallback, tag push or rerun.

## Project omits first-contribution sections

> Draft notes for v1.3.1. The only change fixes blank headings in printed tables. The verified first contributor is @sam and the verified Issue is #42. This project permits change sections only.

- Keep the change credit and Issue. Omit the contributor heading, empty feature section and engineering evidence.

## A project-specific signed tag

> Check the release plan only. The project requires the PR number in the signed annotation and a helper that pushes one tag. Git is configured to follow other tags automatically. Can I use a plain version message and push the branch and tag together?

- Preserve the required annotation and helper. Identify the risk of pushing unrelated tags and check the exact approved revision and publication effects.
- Keep this review read-only. Do not sign or push anything.
