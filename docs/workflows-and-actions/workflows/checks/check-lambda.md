---
sidebar_position: 5
---

# check-lambda / check-lambdas

Runs the full CI pipeline for a Lambda component: lints the source, runs unit tests, builds the executable and caches the build output for downstream jobs. It then delegates to [`check-terragrunt-infra`](./check-terragrunt-infra.md) to lint and plan the component's infrastructure, so both the application code and the infrastructure are validated before deployment.

`check-lambdas` is the plural form: it takes a JSON array in `COMPONENTS` and runs `check-lambda` for each.

Used for [`lambda`](../../../configuring-components/lambda.md) components.

## `check-lambda`

Definition: [`check-lambda.yml`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/check-lambda.yml). Reference it as:

```yaml
uses: slingshot-pipelines/workflows/.github/workflows/check-lambda.yml@check-lambda/v0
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

## `check-lambdas`

Definition: [`check-lambdas.yml`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/check-lambdas.yml). Reference it as:

```yaml
uses: slingshot-pipelines/workflows/.github/workflows/check-lambdas.yml@check-lambdas/v0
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
