---
sidebar_position: 2
---

# Reusable workflows

All reusable workflows live in [`slingshot-pipelines/workflows`](https://github.com/slingshot-pipelines/workflows) and are referenced as `slingshot-pipelines/workflows/.github/workflows/<name>.yml@<name>/<version>`. Inputs, secrets and outputs for each are tabulated in the repository's `docs/<name>/README.md`.

## Check

Run on pull requests, for components that changed.

| Workflow | Component type | What it does |
|----------|----------------|--------------|
| `check-components` | n/a | Validates the `.components` manifest: the project defines a name, and every component has `component`, `type` and `path`. Takes no inputs |
| `check-github-workflows` | n/a | Runs [actionlint](https://github.com/rhysd/actionlint) against the repository's own GitHub workflow files |
| `check-github-action(s)` | [`github-action`](../configuring-components/github-action.md) | Lints and tests a GitHub Action, and optionally regenerates its docs (`GENERATE_DOCS`) |
| `check-json-schemas` (plural only: takes `COMPONENTS`) | [`json-schemas`](../configuring-components/json-schemas.md) | Checks a collection of JSON Schemas |
| `check-lambda(s)` | [`lambda`](../configuring-components/lambda.md) | Lints, tests and builds the source, then delegates to `check-terragrunt-infra` for the infrastructure |
| `check-library` / `check-libraries` | [`library`](../configuring-components/library.md) | Lints and tests a library |
| `check-s3-website(s)` | [`s3-website`](../configuring-components/s3-website.md) | Builds the site and checks the infrastructure in `subpaths.infra` |
| `check-terraform-module` | [`terraform-module`](../configuring-components/terraform-module.md) | Formats and lints a single module, regenerating its docs |
| `check-terraform-modules` | [`terraform-modules`](../configuring-components/terraform-modules.md) | Formats and lints a directory of modules |
| `check-terragrunt-infra(s)` | [`terragrunt-infra`](../configuring-components/terragrunt-infra.md) | Lints the changed stacks, runs `terragrunt-plan` and posts the plan to the pull request |

## Deploy

Run once per environment, from your own deploy workflow. See [Writing a deploy workflow](./deploy-workflows.md).

| Workflow | Component type | What it does |
|----------|----------------|--------------|
| `deploy-sequence-start` | any deployable type | Starts the [deployment sequence](../concepts.md#how-a-sequence-runs) for a changed component (`COMPONENT`). Uses the optional `WRITER_APP_CLIENT_ID` and `WRITER_APP_PRIVATE_KEY` secrets |
| `deploy-lambda` | [`lambda`](../configuring-components/lambda.md) | Builds the function, then delegates to `deploy-terragrunt-infra` |
| `deploy-s3-website` | [`s3-website`](../configuring-components/s3-website.md) | Builds the site, then applies its Terragrunt stacks, which upload the files |
| `deploy-terragrunt-infra` | [`terragrunt-infra`](../configuring-components/terragrunt-infra.md) | Applies the changed stacks for an environment in parallel |

## Release

| Workflow | Component type | What it does |
|----------|----------------|--------------|
| `release-library` / `release-libraries` | [`library`](../configuring-components/library.md) | Tags the next patch version and publishes a GitHub release |
| `release-terraform-module` | [`terraform-module`](../configuring-components/terraform-module.md) | Tags a module release plus floating major and minor tags |
| `release-terraform-modules` | [`terraform-modules`](../configuring-components/terraform-modules.md) | Tags each changed module |
| `tag-and-release` | n/a | Computes the next semver tag, pushes it and creates a release, optionally updating floating tags. Called by the release workflows |

## Building blocks

Called by the workflows above rather than directly: `terragrunt-plan`, `terragrunt-apply`, and `terragrunt-unlock`. The last is also a recovery tool: run it by hand to remove a state lock left behind by an interrupted run.
