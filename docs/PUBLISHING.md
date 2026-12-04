# Publishing to npm

The `publish.yml` workflow validates the package on pushes to `main` and pull requests targeting `main`. It installs dependencies without lifecycle scripts, runs the publication linter, builds the node, and creates a `.tgz` package. Each successful validation uploads that package as a downloadable Actions artifact.

Publication runs only when a `v*` tag is pushed or when a maintainer manually runs the workflow with the `publish` option enabled. The publication job downloads the exact artifact from the validation job and publishes it with npm provenance. It does not rebuild or repack the package.

## Configure trusted publishing once

Sign in to npm as `dsiqueira`, then open the settings for [`n8n-nodes-cnpj-hub`](https://www.npmjs.com/package/n8n-nodes-cnpj-hub). Under **Trusted publishing**, add a **GitHub Actions** publisher with these values:

| Field | Value |
| --- | --- |
| Organization or user | `dssiqueira` |
| Repository | `n8n-nodes-cnpj-hub` |
| Workflow filename | `publish.yml` |
| Environment name | Leave empty |
| Allowed actions | Enable **Allow npm publish** |

The GitHub owner is `dssiqueira`, with two consecutive `s` characters after `d`. The npm account is `dsiqueira`. The workflow filename is only `publish.yml`, without its directory.

Save the configuration and complete any npm authentication challenge. A new trusted publisher must complete a successful publication within two days or its configuration expires. If that happens, recreate it before publishing.

GitHub supplies a short-lived OIDC identity. No `NPM_TOKEN` secret or local `npm login` is required. The workflow uses Node.js 24 and npm 11.21.3. Keep the GitHub repository public and keep `repository.url` in `package.json` pointed at this repository so npm can attach provenance.

## Release version 0.2.0

1. Commit and push the intended release to `main`, including `package.json`, `package-lock.json`, and the workflow. The package version must be `0.2.0` and must not already exist on npm.
2. Wait for **Validate and publish** to pass. Review the file list in **Pack the built package** or download its `npm-package-…` artifact.
3. Create the release tag on that reviewed commit and push it:

   ```bash
   git tag v0.2.0
   git push origin v0.2.0
   ```

4. Follow the tag's Actions run. It validates and packs the tagged commit, then publishes that run's exact tarball. A tag whose version differs from `package.json` fails validation.
5. Check the published version and provenance:

   ```bash
   npm view n8n-nodes-cnpj-hub@0.2.0 version dist
   ```

For later releases, update both package files to a new version and use the matching `v<version>` tag. npm versions cannot be overwritten.

## Manual publication

In GitHub, open **Actions → Validate and publish → Run workflow**. Select the intended branch or tag and enable **Publish the validated package to npm**. Leave this option disabled to run validation without publishing. A manual run against a `v*` tag still checks that the tag matches the package version.

The selected version must not already be published. If validation passed but publication failed because trusted publishing was not configured yet, configure it in npm and rerun the failed publication job while its artifact is still available. If the artifact has expired, rerun the entire workflow to build it again.

For authentication failures, check the GitHub owner, repository, workflow filename, the empty environment field, and **Allow npm publish** in the npm settings. A publisher permitted only to stage packages cannot run this workflow's direct publication step.

References: [npm trusted publishing](https://docs.npmjs.com/trusted-publishers/), [npm provenance](https://docs.npmjs.com/generating-provenance-statements/), and the [n8n starter publication workflow](https://github.com/n8n-io/n8n-nodes-starter/blob/master/.github/workflows/publish.yml).
