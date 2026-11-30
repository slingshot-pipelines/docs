---
sidebar_position: 1
---

# Checks

Checks run on pull requests, for the components that changed. Most come in a singular and a plural form, documented on the same page: the plural form takes a JSON list in `COMPONENTS` and runs the singular one for each.

| Workflow | Component type | What it does |
|---|---|---|
| [`check-components`](./check-components.md) | n/a | Validates the `.components` manifest. |
| [`check-github-workflows`](./check-github-workflows.md) | n/a | Runs [actionlint](https://github.com/rhysd/actionlint) against the repository's own GitHub workflow files, to catch syntax errors, invalid expressions and other common CI configuration mistakes before they are merged. |
| [`check-github-action`](./check-github-action.md) / `check-github-actions` | [`github-action`](../../../configuring-components/github-action.md) | Lints and tests a GitHub Action component. |
| [`check-json-schemas`](./check-json-schemas.md) | [`json-schemas`](../../../configuring-components/json-schemas.md) | Lints and formats a collection of JSON Schemas with [`jsonschema`](https://github.com/sourcemeta/jsonschema), committing any formatting changes it makes. |
| [`check-lambda`](./check-lambda.md) / `check-lambdas` | [`lambda`](../../../configuring-components/lambda.md) | Runs the full CI pipeline for a Lambda component: lints the source, runs unit tests, builds the executable and caches the build output for downstream jobs. |
| [`check-library`](./check-library.md) / `check-libraries` | [`library`](../../../configuring-components/library.md) | Runs CI checks for a library component: lints the source and runs unit tests. |
| [`check-s3-website`](./check-s3-website.md) / `check-s3-websites` | [`s3-website`](../../../configuring-components/s3-website.md) | Runs CI checks for a static website component destined for S3 and CloudFront. |
| [`check-terraform-module`](./check-terraform-module.md) | [`terraform-module`](../../../configuring-components/terraform-module.md) | Lints a single Terraform module. |
| [`check-terraform-modules`](./check-terraform-modules.md) | [`terraform-modules`](../../../configuring-components/terraform-modules.md) | Lints a directory of reusable Terraform modules. |
| [`check-terragrunt-infra`](./check-terragrunt-infra.md) / `check-terragrunt-infras` | [`terragrunt-infra`](../../../configuring-components/terragrunt-infra.md) | Validates a component's Terragrunt infrastructure on pull requests. |
| [`terragrunt-plan`](./terragrunt-plan.md) | n/a | Plans Terragrunt infrastructure changes for a set of stacks in parallel. |
