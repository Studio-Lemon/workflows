# Theme Release Workflow

This reusable `theme-release` workflow can be called from a central `.github` repository or from other repositories to build and publish a WordPress theme ZIP.

## Overview

The workflow automates the process of creating a release-ready ZIP archive for WordPress themes. It packages your theme files, optionally builds blocks, and creates a GitHub release with the ZIP file attached.

## Features

- ✅ Creates clean ZIP archives with proper directory structure
- ✅ Includes `dist` folder automatically if present
- ✅ Includes `blocks` folder automatically if present
- ✅ Optional block building with yarn
- ✅ Automatically creates GitHub releases on tag push
- ✅ No manual unzip/rezip steps - uses efficient `git archive` with `--add-file` approach

## Inputs

### `theme_name` (required)

- **Type:** `string`
- **Description:** Logical theme name (e.g., `lemon-theme`). The workflow will append `.zip` to create the archive filename.
- **Default:** `'theme'`

### `build_blocks` (optional)

- **Type:** `boolean`
- **Description:** Whether to build blocks before creating the ZIP. When enabled, runs `yarn install` and `yarn run blocks:build`.
- **Default:** `false`

### `deploy_to_satispress` (optional)

- **Type:** `boolean`
- **Description:** When `true`, deploys the theme to the satispress server via rsync after the release. Requires the `satispress_host` secret (or the `remote_host` input) and the `satispress_ssh_user` and `satispress_ssh_key` secrets. Only runs when the workflow runs for a tag (a published release, or a manual run started from a tag); on a branch the deploy is skipped with a notice, so unreleased code never reaches satispress.
- **Default:** `false`

### `remote_host` (optional)

- **Type:** `string`
- **Description:** SSH hostname of the satispress server. Prefer the `satispress_host` secret, so the host does not appear in public repositories. When both are set, this input wins.

### `remote_port` (optional)

- **Type:** `number`
- **Description:** SSH port of the satispress server.
- **Default:** `22`

## Secrets

> Set these in your repository's **Settings → Secrets and variables → Actions**.

### `satispress_ssh_key` (optional)

- **Description:** Private SSH key used for the rsync deployment. Required when `deploy_to_satispress` is `true`.

### `satispress_host` (optional)

- **Description:** SSH hostname of the satispress server, used when the `remote_host` input is empty. With `secrets: inherit`, name the secret `SATISPRESS_HOST`.

### `satispress_ssh_user` (optional)

- **Description:** SSH user on the satispress server. Kept as a secret to avoid leaking server configuration. Required when `deploy_to_satispress` is `true`.

## How to Use

### Calling from Another Repository (Centralized Approach)

Add this to your theme repository's `.github/workflows` directory (example: `.github/workflows/release.yml`):

```yaml
name: Create Release zip

on:
  release:
    types: [published]
  workflow_dispatch:

jobs:
  release:
    uses: Studio-Lemon/workflows/.github/workflows/theme-release.yml@v1
    with:
      theme_name: "lemon-theme"
      build_blocks: true
    secrets: inherit
```

### With Satispress Deployment

Set `SATISPRESS_HOST`, `SATISPRESS_SSH_KEY` and `SATISPRESS_SSH_USER` as repository secrets, then use `secrets: inherit`. Do **not** put these under `with:` — they are workflow secrets, not inputs.

```yaml
jobs:
  release:
    uses: Studio-Lemon/workflows/.github/workflows/theme-release.yml@v1
    with:
      theme_name: "lemon-theme"
      build_blocks: true
      deploy_to_satispress: true
    secrets: inherit
```

The deploy step uses the [rsync-to-satispress](./rsync-to-satispress.md) action with `type` automatically set to `theme`. Exclude patterns are read from your `.gitattributes` `export-ignore` entries.

### Calling Locally (Same Repository)

You can also call the workflow locally from the same repository:

```yaml
jobs:
  release:
    uses: ./.github/workflows/theme-release.yml
    with:
      theme_name: "my-theme"
      build_blocks: false
```

## Triggers

The workflow is designed to be called via `workflow_call`, meaning it's triggered by other workflows. Common triggers in the calling workflow include:

- **Tag pushes:** Create releases when version tags are pushed
  ```yaml
  on:
    push:
      tags:
        - "v*"
  ```
- **Manual dispatch:** Manually trigger releases from GitHub UI
  ```yaml
  on:
    workflow_dispatch:
  ```

## What Gets Included in the ZIP

1. **Git-tracked files** - All files committed to your repository (via `git archive`)
2. **`dist` folder** - Automatically included if present (compiled assets)
3. **`blocks` folder** - Automatically included if present (built blocks)

### Excluded Files

Files excluded by `.gitattributes` with `export-ignore` will not be included in the ZIP.

## Archive Structure

The created ZIP file will have this structure:

```
theme-name.zip
└── theme-name/
    ├── style.css
    ├── functions.php
    ├── dist/
    │   └── (compiled assets)
    ├── blocks/
    │   └── (built blocks)
    └── (other theme files)
```

## GitHub Release

When triggered by a tag push (refs starting with `refs/tags/`), the workflow will:

1. Create a new GitHub release for that tag
2. Upload the ZIP file as a release asset
3. Make the release publicly available

## Requirements

- Repository must have appropriate permissions for GitHub releases
- If using `build_blocks: true`, repository must have:
  - `package.json` with blocks build script
  - Block building configured in your theme

## Notes

- Use `secrets: inherit` to forward the caller's secrets to the workflow (GitHub Actions will only allow this when calling a workflow in the same organization or with proper permissions)
- The workflow uses an efficient approach that avoids unnecessary unzip/rezip operations
- Build artifacts (`dist`, `blocks`) are added directly to the archive without extraction
- The ZIP file is created in the repository root and named `{theme_name}.zip`

## Example Repositories

Check out these repositories using this workflow:

- (Add your theme repositories here as examples)

## Troubleshooting

### ZIP doesn't include dist or blocks folders

- Ensure these folders exist after the build step
- Check that the folders aren't empty
- Verify the folders are created in the correct location (repository root)

### Block build fails

- Verify `yarn run blocks:build` works locally
- Check that `package.json` includes the blocks build script
- Ensure all dependencies are listed in `package.json`

### No GitHub release is created

- Verify the workflow is triggered by a tag push (`git push --tags`)
- Check repository permissions allow creating releases
- Ensure `secrets: inherit` is set in the calling workflow
