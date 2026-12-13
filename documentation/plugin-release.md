# Plugin Release Workflow

This reusable `plugin-release` workflow can be called from a central `.github` repository or from other repositories to build and publish a WordPress plugin ZIP.

## Inputs

### `plugin_name` (required)

- **Type:** `string`
- **Description:** Logical plugin name (e.g. `lemon-woo`). Used as the ZIP filename and directory prefix inside the archive.
- **Default:** `plugin`

### `node_version` (optional)

- **Type:** `string`
- **Description:** Node.js version to use for building.
- **Default:** `lts/*`

### `deploy_to_satispress` (optional)

- **Type:** `boolean`
- **Description:** When `true`, deploys the plugin to the satispress server via rsync after the release. Requires the `satispress_host` secret (or the `remote_host` input), the `satispress_ssh_user` secret and the `satispress_ssh_key` secret. Only runs when the workflow runs for a tag (a published release, or a manual run started from a tag); on a branch the deploy is skipped with a notice, so unreleased code never reaches satispress.
- **Default:** `false`

### `remote_host` (optional)

- **Type:** `string`
- **Description:** SSH hostname of the satispress server. Prefer the `satispress_host` secret, so the host does not appear in public repositories. When both are set, this input wins.

### `remote_port` (optional)

- **Type:** `number`
- **Description:** SSH port of the satispress server.
- **Default:** `22`

### `composer_install` (optional)

- **Type:** `boolean`
- **Description:** When `true`, runs `composer install --no-dev` after the build and ships `vendor/` in the ZIP and the satispress deployment. Use it for plugins that bundle Composer packages, such as [lemon-plugin-kit](https://github.com/Studio-Lemon/lemon-plugin-kit). Don't list `vendor` as `export-ignore` in `.gitattributes`, or the satispress deployment skips it. Keep packages that need other credentials (e.g. satispress) in `require-dev`.
- **Default:** `false`

### `php_version` (optional)

- **Type:** `string`
- **Description:** PHP version used for `composer install`.
- **Default:** `8.3`

## Secrets

> Set these in your repository's **Settings → Secrets and variables → Actions**.

### `satispress_ssh_key` (optional)

- **Description:** Private SSH key used for the rsync deployment. Required when `deploy_to_satispress` is `true`.

### `satispress_host` (optional)

- **Description:** SSH hostname of the satispress server, used when the `remote_host` input is empty. With `secrets: inherit`, name the secret `SATISPRESS_HOST`.

### `satispress_ssh_user` (optional)

- **Description:** SSH user on the satispress server. Kept as a secret to avoid leaking server configuration. Required when `deploy_to_satispress` is `true`.

### `composer_github_token` (optional)

- **Description:** Token with read access to private GitHub repositories that composer installs. Without it the workflow uses `GITHUB_TOKEN`, which can only read public repositories. With `secrets: inherit`, name the secret `COMPOSER_GITHUB_TOKEN`.

## How to Use

### Calling from Another Repository (Centralized Approach)

```yaml
name: Call plugin release

on:
  workflow_dispatch:

jobs:
  call-release:
    uses: Studio-Lemon/workflows/.github/workflows/plugin-release.yml@v1
    with:
      plugin_name: "lemon-woo"
    secrets: inherit
```

### With Satispress Deployment

Set `SATISPRESS_HOST`, `SATISPRESS_SSH_KEY` and `SATISPRESS_SSH_USER` as repository secrets, then use `secrets: inherit`.

```yaml
jobs:
  call-release:
    uses: Studio-Lemon/workflows/.github/workflows/plugin-release.yml@v1
    with:
      plugin_name: "lemon-woo"
      deploy_to_satispress: true
    secrets: inherit
```

The deploy step uses the [rsync-to-satispress](./rsync-to-satispress.md) action with `type` automatically set to `plugin`. Exclude patterns are read from your `.gitattributes` `export-ignore` entries.

### Calling Locally (Same Repository)

```yaml
jobs:
  call-local:
    uses: ./.github/workflows/plugin-release.yml
    with:
      plugin_name: "lemon-woo"
```

## Notes

- Use `secrets: inherit` to forward the caller's secrets to the called workflow (only allowed within the same organization or with proper permissions).
