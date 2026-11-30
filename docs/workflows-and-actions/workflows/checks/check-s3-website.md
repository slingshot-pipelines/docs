---
sidebar_position: 7
---

# check-s3-website / check-s3-websites

Runs CI checks for a static website component destined for S3 and CloudFront. It installs Node.js dependencies, runs `make lint` and `make unit-test` if those targets exist, then builds the site with `make build`.

The component must declare `subpaths`. The checks run in `subpaths.src`, the build output of `subpaths.build` is cached, and the Terragrunt infrastructure in `subpaths.infra` is checked too (lint and plan) with that build output available, since the website files are uploaded by the infrastructure.

`check-s3-websites` is the plural form: it takes a JSON array in `COMPONENTS` and runs `check-s3-website` for each.

Used for [`s3-website`](../../../configuring-components/s3-website.md) components.

## `check-s3-website`

Definition: [`check-s3-website.yml`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/check-s3-website.yml). Reference it as:

```yaml
uses: slingshot-pipelines/workflows/.github/workflows/check-s3-website.yml@check-s3-website/v1
```

### Inputs

| Input | Type | Required | Default | Description |
|---|---|---|---|---|
| `COMPONENT` | string | true |  |  |
| `TERRAFORM_VERSION` | string | false | `"latest"` |  |
| `TERRAGRUNT_VERSION` | string | false | `"latest"` |  |

### Secrets

| Secret | Required | Description |
|---|---|---|
| `WRITER_APP_CLIENT_ID` | false |  |
| `WRITER_APP_PRIVATE_KEY` | false |  |

### Outputs

None.

## `check-s3-websites`

Definition: [`check-s3-websites.yml`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/check-s3-websites.yml). Reference it as:

```yaml
uses: slingshot-pipelines/workflows/.github/workflows/check-s3-websites.yml@check-s3-websites/v1
```

### Inputs

| Input | Type | Required | Default | Description |
|---|---|---|---|---|
| `COMPONENTS` | string | true |  |  |
| `TERRAFORM_VERSION` | string | false | `"latest"` |  |
| `TERRAGRUNT_VERSION` | string | false | `"latest"` |  |

### Secrets

| Secret | Required | Description |
|---|---|---|
| `WRITER_APP_CLIENT_ID` | false |  |
| `WRITER_APP_PRIVATE_KEY` | false |  |

### Outputs

None.
