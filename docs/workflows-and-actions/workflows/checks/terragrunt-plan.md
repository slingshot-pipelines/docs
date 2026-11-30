---
sidebar_position: 11
---

# terragrunt-plan

Plans Terragrunt infrastructure changes for a set of stacks in parallel. For each stack it assumes the AWS role defined in `stack.yml`, optionally restores a build cache, runs `terragrunt stack run plan` and posts the plan output as a pull request comment.

This is a building block, called by [`check-terragrunt-infra`](./check-terragrunt-infra.md) rather than directly.

Definition: [`terragrunt-plan.yml`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/terragrunt-plan.yml). Reference it as:

```yaml
uses: slingshot-pipelines/workflows/.github/workflows/terragrunt-plan.yml@terragrunt-plan/v0
```

## Inputs

| Input | Type | Required | Default | Description |
|---|---|---|---|---|
| `BUILD_CACHE_KEY` | string | false |  | If set, the action will try to restore a build cache using the specified key |
| `BUILD_CACHE_PATH` | string | false |  | If set, the action will try to restore a build cache for the specified path |
| `COMPONENT` | string | true |  |  |
| `STACKS` | string | false | `"[]"` | JSON array of stacks to plan |
| `STACKS_DIR` | string | true |  |  |
| `TERRAFORM_VERSION` | string | false | `"latest"` |  |
| `TERRAGRUNT_VERSION` | string | false | `"latest"` |  |

## Secrets

| Secret | Required | Description |
|---|---|---|
| `READER_APP_CLIENT_ID` | false | The client ID of the GitHub App used to read from private repositories |
| `READER_APP_PRIVATE_KEY` | false | The private key of the GitHub App used to read from private repositories |
| `TERRAFORM_GITHUB_APP_ID` | false | The ID of the GitHub App used to authenticate Terraform's GitHub provider |
| `TERRAFORM_GITHUB_APP_INSTALLATION_ID` | false | The installation ID of the GitHub App used to authenticate Terraform's GitHub provider |
| `TERRAFORM_GITHUB_APP_PRIVATE_KEY` | false | The private key (PEM contents) of the GitHub App used to authenticate Terraform's GitHub provider |

## Outputs

None.
