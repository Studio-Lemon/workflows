# Studio Lemon Reusable Workflows

Welcome to Studio Lemon's collection of reusable GitHub Actions workflows. This repository contains battle-tested, standardized workflows that help our development teams ship faster and more reliably.

## 🎯 Philosophy

**Don't reinvent the wheel every time.**

We believe in creating once, using everywhere. Instead of copy-pasting workflow configurations across multiple repositories and maintaining them separately, we centralize our common deployment and release patterns here. This approach ensures:

- ✅ **Consistency** across all our projects
- ✅ **Maintainability** - fix once, benefit everywhere
- ✅ **Speed** - new projects get deployment ready in minutes
- ✅ **Reliability** - workflows are battle-tested across multiple projects
- ✅ **Knowledge sharing** - best practices are encoded and documented

## 🚀 Available Workflows

### [Plugin Release](./documentation/plugin-release.md)

**File:** `.github/workflows/plugin-release.yml`

Automates the creation of plugin ZIP archives and GitHub releases.

- Builds plugin with npm/composer dependencies
- Creates clean ZIP archives with dist and blocks folders
- Publishes GitHub releases with assets
- Triggered on Git tags

**Quick Start:**

```yaml
uses: Studio-Lemon/workflows/.github/workflows/plugin-release.yml@v1
with:
  plugin_name: "my-plugin"
secrets: inherit
```

### [Theme Release](./documentation/theme-release.md)

**File:** `.github/workflows/theme-release.yml`

Automates the creation of theme ZIP archives and GitHub releases.

- Builds theme blocks with yarn (optional)
- Creates clean ZIP archives with dist and blocks folders
- Publishes GitHub releases with assets
- Triggered on Git tags

**Quick Start:**

```yaml
uses: Studio-Lemon/workflows/.github/workflows/theme-release.yml@v1
with:
  theme_name: "my-theme"
  build_blocks: true
secrets: inherit
```

### [SpinupWP Deploy](./documentation/spinup-deploy.md)

**File:** `.github/workflows/spinup-deploy.yml`

Complete WordPress theme deployment pipeline for SpinupWP servers.

- Auto-detects theme from repository structure
- Builds Composer dependencies with Satispress support
- Compiles frontend assets with Yarn
- Deploys via rsync to remote servers
- Selects staging (default) or production credentials through GitHub Environments
- Clears SpinupWP caches

**Quick Start:**

```yaml
uses: Studio-Lemon/workflows/.github/workflows/spinup-deploy.yml@v1
secrets: inherit
```

### [Release Please](./documentation/release-please.md)

**File:** `.github/workflows/release-please.yml`

Runs Release Please to create and maintain release pull requests and publish GitHub releases.

- Uses a PAT so release publication can trigger downstream workflows
- Supports custom Release Please configuration and manifest paths
- Requires `contents: write` and `pull-requests: write` permissions

**Quick Start:**

```yaml
on:
  push:
    branches: [main]

permissions:
  contents: write
  pull-requests: write

jobs:
  release-please:
    uses: Studio-Lemon/workflows/.github/workflows/release-please.yml@v1
    secrets:
      release_please_token: ${{ secrets.RELEASE_PLEASE_TOKEN }}
```

### [Plugin Update Checker Sync](./documentation/plugin-update-checker-sync.md)

**File:** `.github/workflows/plugin-update-checker-sync.yml`

Keeps a vendored [plugin-update-checker](https://github.com/YahnisElsts/plugin-update-checker) folder current. Run it on a weekly schedule.

- Detects the installed version and compares it with the latest upstream release
- Replaces the whole library folder with the new release
- Migrates `PucFactory` namespace and loader references in the rest of the codebase
- Lints the changes and opens a pull request with release notes and a migration report
- Closes superseded update pull requests

**Quick Start:**

```yaml
on:
  schedule:
    - cron: "0 6 * * 1"
  workflow_dispatch:

permissions:
  contents: write
  pull-requests: write

jobs:
  puc:
    uses: Studio-Lemon/workflows/.github/workflows/plugin-update-checker-sync.yml@v1
    secrets:
      pr_token: ${{ secrets.RELEASE_PLEASE_TOKEN }}
```

## 🔧 Available Actions

### [rsync to Satispress](./documentation/rsync-to-satispress.md)

**File:** `.github/actions/rsync-to-satispress/action.yml`

Composite action that deploys a theme or plugin to a satispress server via rsync. Reads `.gitattributes` `export-ignore` entries to build the exclude list automatically — no need to maintain excludes in two places.

Built into the `plugin-release` and `theme-release` workflows via the `deploy_to_satispress` input.

**Quick Start:**

```yaml
- uses: Studio-Lemon/workflows/.github/actions/rsync-to-satispress@v1
  with:
    type: theme
    name: wp-lemon
    remote_host: packagist.studiolemon.nl
    satispress_ssh_user: ${{ secrets.SATISPRESS_SSH_USER }}
    satispress_ssh_key: ${{ secrets.SATISPRESS_SSH_KEY }}
```

### [Publish WP Lemon resources](./documentation/publish-resources.md)

**File:** `.github/actions/publish-resources/action.yml`

Composite action that packages agent instructions and optionally publishes
generated docs and the changelog. The caller supplies the source and authenticated
docs checkouts and owns concurrency settings.

```yaml
- uses: Studio-Lemon/workflows/.github/actions/publish-resources@v1
  with:
    publish_docs: 'false'
```

Use `'true'` for full docs-and-agents publication.

## 📖 How to Use

### 1. Call from Another Repository

Create a workflow file in your repository's `.github/workflows/` directory:

```yaml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    uses: Studio-Lemon/workflows/.github/workflows/WORKFLOW_NAME.yml@v1
    with:
      # workflow-specific inputs
    secrets:
      # required secrets
```

### 2. Pick a version

Releases follow [Semantic Versioning](https://semver.org/). Choose the reference after `@`:

| Reference | You get | Use when |
| --- | --- | --- |
| `@v1` | Every non-breaking release in the v1 line | Default for client projects |
| `@v1.2.0` | Exactly that release | You need a fully fixed setup |
| `@main` | Unreleased changes | Testing a change before it is released |

A breaking change ships as a new major version (`v2`). Projects on `@v1` keep working until you move them over. See the [releases](https://github.com/Studio-Lemon/workflows/releases) for changelogs.

## 🛠 Development

### Releasing

Releases are automated with [Release Please](./documentation/release-please.md) through `.github/workflows/release.yml`:

1. Merge pull requests into `main` with [Conventional Commit](https://www.conventionalcommits.org/) titles: `fix:` gives a patch, `feat:` a minor and `feat!:` or a `BREAKING CHANGE:` footer a major release.
2. Release Please keeps a release pull request open with the next version and the changelog.
3. Merging that pull request tags the release (e.g. `v1.3.0`), publishes it and moves the major tag (`v1`) to it.

Workflows here call the actions in this repository by version, not by `@main`, so a release always uses the actions of the same release. Mark those references with `# x-release-please-version` and list the workflow file under `extra-files` in `release-please-config.json`; the release pull request then updates them:

```yaml
uses: Studio-Lemon/workflows/.github/actions/rsync-to-satispress@v1.0.0 # x-release-please-version
```

The `RELEASE_PLEASE_TOKEN` secret needs the `workflow` scope (or *Workflows: write* for a fine-grained token), because release pull requests change files in `.github/workflows/`.

### Adding New Workflows or Actions

1. Create the workflow file in `.github/workflows/` or the action in `.github/actions/<name>/action.yml`
2. Add `workflow_call` trigger (workflows) or `runs: using: composite` (actions) with appropriate inputs and secrets
3. When it uses an action from this repository, reference it by version as described under [Releasing](#releasing)
4. Document it in the `documentation/` folder
5. Update this README

### Workflow Design Principles

- **Make inputs optional where possible** - provide sensible defaults
- **Auto-detect configuration** from repository structure when feasible
- **Centralize common secrets** in this repository to reduce setup burden
- **Fail fast** with clear error messages
- **Document everything** - inputs, outputs, secrets, and usage examples

## 📚 Resources

- [GitHub Actions Reusable Workflows Documentation](https://docs.github.com/en/actions/using-workflows/reusing-workflows)
- [GitHub Actions Secrets Documentation](https://docs.github.com/en/actions/security-guides/encrypted-secrets)
- [Studio Lemon Development Guidelines](https://github.com/Studio-Lemon)

---

**Studio Lemon** • Building better workflows, one commit at a time 🍋
