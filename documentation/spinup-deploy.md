# SpinupWP Deploy Workflow

This reusable `spinup-deploy` workflow (`.github/workflows/spinup-deploy.yml`) can be called from a central `.github` repository or from other repositories to build and deploy WordPress themes to SpinupWP servers. Set `initial_deploy: true` for the first deployment of a site.

## Features

- **Auto-detects theme name** from `web/app/themes/` directory (or accepts manual override)
- **Configurable PHP and Node.js versions**
- **Optional SATISPRESS_TOKEN** from the calling repository or organization
- **Upfront validation** of the environment, SSH credentials and SSH connection, before anything is built
- **Full build pipeline** with Composer dependencies and Yarn asset compilation
- **Rsync deployment** to remote server
- **Staging and production targets** using GitHub Environment secrets (staging by default)
- **Cache clearing** via SpinupWP CLI
- **Initial deploy** (`initial_deploy: true`) also creates `files/.env` on the server from `.env.example`, unless one already exists

## How to call from another repository (centralized `.github` repo)

Add this to the calling repository's `.github/workflows` directory (example: `.github/workflows/deploy-staging.yml`):

### Simple Initial Deploy
```yaml
name: Initial Deploy to Staging

on:
    workflow_dispatch:

jobs:
    deploy:
        uses: Studio-Lemon/workflows/.github/workflows/spinup-deploy.yml@v1
        secrets: inherit
        with:
            initial_deploy: true
```

### Simple Regular Deploy
```yaml
name: Deploy to Staging
on:
    push:
        branches: [staging]
jobs:
    deploy:
        uses: Studio-Lemon/workflows/.github/workflows/spinup-deploy.yml@v1
        secrets: inherit
```

### Advanced usage (custom configuration)
```yaml
name: Deploy to Staging

on:
    push:
        branches: [staging]
    workflow_dispatch:

jobs:
    deploy:
        uses: Studio-Lemon/workflows/.github/workflows/spinup-deploy.yml@v1
        with:
            theme: 'my-custom-theme'  # Optional - will auto-detect if not provided
            php_version: '8.4'        # Optional - defaults to '8.3'
            node_version: '22'        # Optional - defaults to 'lts/*'
        secrets:
            SSH_KEY: ${{ secrets.SSH_KEY }}
            SSH_USER: ${{ secrets.SSH_USER }}
            SSH_HOST: ${{ secrets.SSH_HOST }}
            SATISPRESS_TOKEN: ${{ secrets.CUSTOM_SATISPRESS_TOKEN }}  # Optional override
```

### Deploy to production

For a fixed production target, select the `production` GitHub Environment.
This is an alternative to the single dropdown workflow below, not an additional
workflow you need to maintain.

```yaml
name: Deploy to Production

on:
    workflow_dispatch:

jobs:
    deploy:
        uses: Studio-Lemon/workflows/.github/workflows/spinup-deploy.yml@v1
        with:
            environment: production
        secrets: inherit
```

### Choose the target for a manual deployment

Use one calling workflow with a dropdown. The reusable workflow binds each
server-facing job to the selected GitHub Environment and reads its secrets:

```yaml
name: Deploy

on:
    workflow_dispatch:
        inputs:
            environment:
                description: Deployment target
                required: true
                type: choice
                default: staging
                options:
                    - staging
                    - production

jobs:
    deploy:
        uses: Studio-Lemon/workflows/.github/workflows/spinup-deploy.yml@v1
        with:
            environment: ${{ inputs.environment }}
        secrets: inherit
```

No conditional secret expressions or target-prefixed secret names are needed.
Configure `SSH_USER` and `SSH_HOST` in both environments, as described below.
The `environment` binding belongs inside the reusable workflow; GitHub does
not allow it on the caller's `uses` job.

## How to call locally (same repo)

You can also call the workflow locally (from the same repository) by using a `uses` reference to the local path:

```yaml
jobs:
    deploy-local:
        uses: ./.github/workflows/spinup-deploy.yml
        with:
            theme: 'my-theme'
        secrets: inherit
```

## Required Repository Structure

Your calling repository should have this structure:
```
├── web/
│   └── app/
│       └── themes/
│           └── your-theme-name/
│               ├── resources/
│               │   └── assets/
│               │       └── config.json.example
│               ├── yarn.lock
│               └── package.json
├── composer.json
├── .env.example        # only needed for an initial deploy
└── .github/
    └── workflows/
        └── deploy.yml
```

## Setup Instructions

### 1. Create environments in the calling repository

Under **Settings > Environments**, create `staging` and `production`. Use the
same secret names in each environment:

| Environment | Secret | Value |
|-------------|--------|-------|
| `staging` | `SSH_USER` | Staging site's SSH username |
| `staging` | `SSH_HOST` | Staging server hostname |
| `production` | `SSH_USER` | Production site's SSH username |
| `production` | `SSH_HOST` | Production server hostname |

### 2. Configure shared secrets

Under **Settings > Secrets and variables > Actions**, add:

- `SSH_KEY`: Shared SSH private key authorized for both targets
- `SATISPRESS_TOKEN`: Satispress token for the Composer build, only needed when the project installs Satispress packages. On the GitHub Free plan, private repositories cannot use organization secrets, so add it to the repository itself

If SSH keys differ, put `SSH_KEY` in each environment instead. Environment
secrets take precedence over repository or organization secrets with the same
name. Keep `SATISPRESS_TOKEN` at repository or organization scope because build
jobs do not bind to a deployment environment. Secrets stored only in the
`Studio-Lemon/workflows` repository are not available to callers.

Pass `secrets: inherit` from the caller, as shown in the dropdown example.
Explicit same-name secret mappings, as in the advanced example, also work.
The `validate` job runs first: it checks for missing credentials and an invalid
SSH key, then opens a test SSH connection. If that fails, nothing is built or
deployed.

### Compatibility and environment protections

Existing callers still default to staging. Repository-level SSH secrets remain
usable as fallbacks, but for a two-target setup remove repository/organization
`SSH_USER` and `SSH_HOST` fallbacks after populating both environments. Otherwise
a missing environment secret can resolve to a shared value instead of failing.
The workflow checks that credentials exist and can log in; it cannot verify that a host
actually belongs to the selected environment.

Create both environments explicitly before deployment. GitHub can create a
referenced environment automatically, without secrets or protection rules.
Required reviewers and branch restrictions are optional settings on each
environment. They apply to every environment-bound job, so the separate
validate, PHP, theme, cache and initial environment-file jobs can each require
approval. With required reviewers, the first approval is needed before the build
starts, because the connection test uses the environment's secrets.
Build jobs remain environment-independent.

Both targets must use the existing remote layout: `files` for PHP files and
`files/web/app/themes/` for themes. No server configuration is changed.

## Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `environment` | GitHub Environment selecting deployment secrets: `staging` or `production` | No | `staging` |
| `initial_deploy` | First deployment of a site: also creates `files/.env` from `.env.example` (see Notes) | No | `false` |
| `theme` | Theme name (e.g. 'lemon-theme') | No | Auto-detected from `web/app/themes/` |
| `php_version` | PHP version to use | No | `'8.3'` |
| `node_version` | Node.js version to use | No | `'lts/*'` |

## Secrets

| Secret | Description | Required |
|--------|-------------|----------|
| `SSH_KEY` | SSH private key from selected environment or shared repository/organization secrets | Yes |
| `SSH_USER` | SSH username from selected environment | Yes |
| `SSH_HOST` | SSH hostname from selected environment | Yes |
| `SATISPRESS_TOKEN` | Repository/organization Satispress authentication token | No |

Use `secrets: inherit` or explicitly pass the names in the caller. The `SSH_*`
secrets are needed to deploy, but the workflow declares them as optional: GitHub
checks required secrets before a job binds to its environment, so it would reject
secrets stored only in `staging` or `production`. Each server-facing job checks
that the values are nonempty before connecting.

## What the workflow does

1. **Validate** the environment name and SSH credentials, and test the SSH connection
2. **Checkout** the calling repository
3. **Auto-detect theme** from `web/app/themes/` directory (unless specified)
4. **Setup PHP** with specified version
5. **Install Composer dependencies** without dev packages, with Satispress authentication and an authoritative classmap autoloader
6. **Setup Node.js** and install Yarn dependencies
7. **Build assets** (copies `resources/assets/config.json.example` to `config.json`, replaces `wp-lemon-child` with the theme name and runs `yarn run production`)
8. **Rsync Bedrock and Composer files** to server (excluding theme directory), including Composer-installed mu-plugins, and remove plugins that are no longer in Composer (see Notes)
9. **Deploy theme** via rsync to server
10. **Clear cache** using SpinupWP CLI
11. **Production only:** send the wp-lemon diagnostics with `wp lemon send-diagnostics` (see Notes)
12. **Initial deploy only:** create `files/.env` from `.env.example` when the server has none (see Notes)

## Notes

- Unsupported or empty environment values fail before SSH-key validation or any build/deployment work.
- With `initial_deploy: true`, `files/.env` is made from the caller's `.env.example` (the job fails if that file is missing): every salt gets a fresh random value and `WP_ENV` is set to the selected environment (`staging` or `production`). The job fails if a `generateme` placeholder is left (salts are masked in the log). An existing `files/.env` is never overwritten, so re-running an initial deploy is safe. Database credentials and `WP_HOME` can't be known here: the job warns when they are still template values, and you set them on the server.
- From the repository root, only `web/`, `config/`, `vendor/`, `composer.json`, `composer.lock` and `wp-cli.yml` are deployed. Anything else, such as `README.md`, `yarn.lock`, `node_modules/` or `scripts/`, stays off the server. Other root files that an earlier deploy put on the server are not deleted: remove them by hand once.
- The theme files and built assets are passed between jobs as artifacts, which are deleted once the theme is deployed. If the theme deploy fails they are kept for one day, so you can re-run the failed jobs. After a successful theme deploy, use "Re-run all jobs" instead of re-running only the theme deploy job.
- Nothing is sent to the server until both the Composer and the theme build have succeeded. The PHP files go first; if that fails, the theme is not deployed.
- Database dumps (`*.sql`, `*.sql.gz`, `*.sql.zip`) are never sent. Dumps that an earlier deploy put outside the themes directory stay on the server: delete them by hand.
- Theme build files are not deployed, and are removed from the server if they are there: `resources/assets/`, `composer.json` and `composer.lock` in the root of each theme, and `package.json`, `package-lock.json`, `yarn.lock` and `node_modules`. The site must use the built files in `dist/`, not `resources/assets/`.
- `require-dev` packages are not deployed. A plugin the site needs belongs in `require`.
- A plugin or mu-plugin that was in the previous deploy's Composer packages and is not in this build is deleted from the server. The workflow compares the build with `files/vendor/composer/installed.json` on the server. Plugins that Composer never installed, uploads and other files are left alone.
- Production approval gates and branch restrictions are configured on the calling repository's GitHub Environment, not added by this workflow.
- Composer builds an authoritative classmap (`--classmap-authoritative`): its autoloader only finds classes that exist during the build. Classes generated on the server afterwards need their own autoloader.
- Use `secrets: inherit` when calling from the same organization
- The workflow expects a `resources/assets/config.json.example` file in the theme; it is copied to `config.json` during the build, with `wp-lemon-child` replaced by the theme name
- Theme auto-detection finds the first directory in `web/app/themes/`
- If no SATISPRESS_TOKEN is provided, the build stops with an error when `composer.lock` contains Satispress packages. Other projects continue without Satispress authentication.
- The workflow runs `wp spinupwp cache purge-site` to clear caches after deployment
- After a successful production deploy, the workflow runs `wp lemon send-diagnostics` on the server. If that fails, for example because the site's wp-lemon version does not have the command yet, the step shows an error but the deployment still succeeds. Staging is skipped, because the command only sends when `WP_ENV` is `production`.

This README is intentionally concise — edit as needed for your org's conventions.