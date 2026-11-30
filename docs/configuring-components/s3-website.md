---
sidebar_position: 5
---

# s3-website

A static website deployed to S3 and served through CloudFront. A single component can hold the website source, its build output and the infrastructure that hosts it.

## Definition

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/slingshot-pipelines/jsonschemas/main/schemas/component/v1/component.schema.json

component: site
type: s3-website
path: site
subpaths:
  src: src
  build: dist
  infra: infra
```

The `v2` workflows require `subpaths`. A component without it is still valid against the schema and keeps working with the `v1` workflows, see [migrating from v1](#migrating-from-v1).

## Fields

| Field | Required | Description |
|-------|----------|-------------|
| `component` | yes | Name of the component |
| `type` | yes | `s3-website` |
| `path` | yes | Directory containing the component |
| `subpaths.src` | with `subpaths` | Path to the website source code (relative to `path`) |
| `subpaths.build` | with `subpaths` | Path for the built website files that the infrastructure uploads (relative to `path`) |
| `subpaths.infra` | with `subpaths` | Path to the website infrastructure (relative to `path`), containing Terragrunt `units` and `stacks` |
| `deployments` | no | Per-component [environments and sequence](../concepts.md#deployments--environments) |

`subpaths` is required by the `v2` workflows and is all or nothing: when present, `src`, `build` and `infra` are all required. No other fields are allowed. The schema is [`s3-website.schema.json`](https://github.com/slingshot-pipelines/jsonschemas/blob/main/schemas/component-types/v1/s3-website.schema.json).

## Workflows

| Stage | Workflow | Inputs |
|-------|----------|--------|
| Check | [`check-s3-website`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/check-s3-website.yml), [`check-s3-websites`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/check-s3-websites.yml) | `COMPONENT`, `TERRAFORM_VERSION` (optional), `TERRAGRUNT_VERSION` (optional) |
| Deploy | [`deploy-s3-website`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/deploy-s3-website.yml) | `COMPONENT`, `ENVIRONMENT`, `TAG`, `TERRAFORM_VERSION` (optional), `TERRAGRUNT_VERSION` (optional), `SLACK_CHANNEL` (optional) |

The plural workflow (`check-*s`, `release-*ies`) takes a JSON list in `COMPONENTS` and runs the singular workflow for each. Workflow inputs and secrets are documented in the [workflows repository](https://github.com/slingshot-pipelines/workflows).

## How it works

**Check.** The workflow installs dependencies in the source directory and runs `make lint` and `make unit-test` when the component's Makefile defines those targets, then builds the site with `make build`. The build output is cached, and the Terragrunt infrastructure in `subpaths.infra` is linted and planned with that output available.

**Deploy.** The workflow checks out the tag, builds the site with `make build`, caches the build output and applies the Terragrunt stacks in `subpaths.infra/stacks` for the environment, with the build output restored for Terraform to read. Nothing else deploys the site, like a [`lambda`](./lambda.md), so the files can never be uploaded before the bucket exists.

The [`terraform-s3-website`](https://github.com/slingshot-pipelines/terraform-s3-website) module does the deployment from Terraform:

- When the contents of the build output change, the module runs `aws s3 sync` and then a CloudFront invalidation for `/*`. Unchanged builds do nothing. Files are not tracked as individual Terraform resources, so large sites don't bloat the state.
- HTML files and `manifest.json` are uploaded with `max-age=0, must-revalidate`; everything else uses a long-lived, immutable cache header.
- Files that are no longer in the build output are deleted from the bucket.

The apply role needs access to the bucket (`s3:ListBucket`, `s3:PutObject`, `s3:DeleteObject`) and `cloudfront:CreateInvalidation`, and the runner needs the AWS CLI.

```hcl
# <subpaths.infra>/units/site/terragrunt.hcl
terraform {
  source = "git::https://github.com/slingshot-pipelines/terraform-s3-website.git?ref=v1.0.0"
}

inputs = {
  name       = "my-site"
  build_path = "${get_repo_root()}/site/dist" # the component's subpaths.build
}
```

The build variables for each environment come from `deployments/<environment>/deployment.yml` in the component directory. The role used to apply the infrastructure comes from the stack's `stack.yml`, as for any other Terragrunt stack.

```yaml
env:            # optional; exported as environment variables for `make build`
  API_URL: https://api.example.com
```

### Migrating from v1

The `v1` workflows uploaded the build output with the AWS CLI after applying the infrastructure, and read `assume-role-arn`, `s3-bucket` and `cf-distribution` from `deployment.yml`. To move to `v2`:

1. Declare `subpaths` (`src`, `build`, `infra`) on the component.
2. Manage the bucket and distribution with the `terraform-s3-website` module, passing the build output as `build_path`.
3. Remove `assume-role-arn`, `s3-bucket` and `cf-distribution` from `deployment.yml`; only `env` is still read.
4. Switch the check and deploy workflows to their `v2` tags.
