---
sidebar_position: 10
---

# check-terragrunt-infra / check-terragrunt-infras

Validates a component's Terragrunt infrastructure on pull requests. It detects which stacks changed (or checks all of them when `ALL` is set), lints the Terraform and Terragrunt code, then runs [`terragrunt-plan`](./terragrunt-plan.md) on each affected stack and posts the plan to the pull request. Optionally restores a build cache, so artifacts such as Lambda builds are available during planning.

`check-terragrunt-infras` is the plural form: it takes a JSON array in `COMPONENTS` and runs `check-terragrunt-infra` for each.

Used for [`terragrunt-infra`](../../../configuring-components/terragrunt-infra.md) components.

## `check-terragrunt-infra`

Definition: [`check-terragrunt-infra.yml`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/check-terragrunt-infra.yml). Reference it as:

```yaml
uses: slingshot-pipelines/workflows/.github/workflows/check-terragrunt-infra.yml@check-terragrunt-infra/v0
```

### Inputs

| Input | Type | Required | Default | Description |
|---|---|---|---|---|
| `ALL` | boolean | false | `false` |  |
| `BUILD_CACHE_KEY` | string | false |  | If set, the action will try to restore a build cache using the specified key |
| `BUILD_CACHE_PATH` | string | false |  | If set, the action will try to restore a build cache for the specified path |
| `COMPONENT` | string | true |  |  |
| `TERRAFORM_VERSION` | string | false | `"latest"` |  |
| `TERRAGRUNT_VERSION` | string | false | `"latest"` |  |

### Secrets

| Secret | Required | Description |
|---|---|---|
| `READER_APP_CLIENT_ID` | false |  |
| `READER_APP_PRIVATE_KEY` | false |  |
| `TERRAFORM_GITHUB_APP_ID` | false |  |
| `TERRAFORM_GITHUB_APP_INSTALLATION_ID` | false |  |
| `TERRAFORM_GITHUB_APP_PRIVATE_KEY` | false |  |
| `WRITER_APP_CLIENT_ID` | false |  |
| `WRITER_APP_PRIVATE_KEY` | false |  |

### Outputs

None.

## `check-terragrunt-infras`

Definition: [`check-terragrunt-infras.yml`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/check-terragrunt-infras.yml). Reference it as:

```yaml
uses: slingshot-pipelines/workflows/.github/workflows/check-terragrunt-infras.yml@check-terragrunt-infras/v0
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
| `READER_APP_CLIENT_ID` | false |  |
| `READER_APP_PRIVATE_KEY` | false |  |
| `TERRAFORM_GITHUB_APP_ID` | false |  |
| `TERRAFORM_GITHUB_APP_INSTALLATION_ID` | false |  |
| `TERRAFORM_GITHUB_APP_PRIVATE_KEY` | false |  |
| `WRITER_APP_CLIENT_ID` | false |  |
| `WRITER_APP_PRIVATE_KEY` | false |  |

### Outputs

None.
