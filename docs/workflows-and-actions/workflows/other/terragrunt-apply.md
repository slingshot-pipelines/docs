---
sidebar_position: 2
---

# terragrunt-apply

Applies Terragrunt infrastructure changes for a set of stacks in parallel. For each stack it assumes the AWS role defined in `stack.yml`, optionally restores a build cache and runs `terragrunt stack run apply`.

This is a building block, called by [`deploy-terragrunt-infra`](../deployment/deploy-terragrunt-infra.md) rather than directly. The apply job sets its GitHub [`environment`](https://docs.github.com/en/actions/deployment/targeting-different-environments/using-environments-for-deployment) to the `STACK` input, so protection rules and environment secrets apply, and the AWS OIDC `sub` claim becomes `repo:<owner>/<repo>:environment:<STACK>`.

Definition: [`terragrunt-apply.yml`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/terragrunt-apply.yml). Reference it as:

```yaml
uses: slingshot-pipelines/workflows/.github/workflows/terragrunt-apply.yml@terragrunt-apply/v1
```

## Inputs

| Input | Type | Required | Default | Description |
|---|---|---|---|---|
| `BUILD_CACHE_KEY` | string | false |  | If set, the action will try to restore a build cache using the specified key |
| `BUILD_CACHE_PATH` | string | false |  | If set, the action will try to restore a build cache for the specified path |
| `COMPONENT` | string | true |  |  |
| `SLACK_CHANNEL` | string | false |  | If set (along with the SLACK_BOT_TOKEN secret), a Slack message announcing the deployment result will be sent to this channel |
| `STACK` | string | true |  | The stack to deploy |
| `STACKS_DIR` | string | true |  |  |
| `TAG` | string | true |  |  |
| `TERRAFORM_VERSION` | string | false | `"latest"` |  |
| `TERRAGRUNT_VERSION` | string | false | `"latest"` |  |

## Secrets

| Secret | Required | Description |
|---|---|---|
| `READER_APP_CLIENT_ID` | false | The client ID of the GitHub App used to read from private repositories |
| `READER_APP_PRIVATE_KEY` | false | The private key of the GitHub App used to read from private repositories |
| `SLACK_BOT_TOKEN` | false | If set (along with the SLACK_CHANNEL input), a Slack message announcing the deployment result will be sent |
| `TERRAFORM_GITHUB_APP_ID` | false | The ID of the GitHub App used to authenticate Terraform's GitHub provider |
| `TERRAFORM_GITHUB_APP_INSTALLATION_ID` | false | The installation ID of the GitHub App used to authenticate Terraform's GitHub provider |
| `TERRAFORM_GITHUB_APP_PRIVATE_KEY` | false | The private key (PEM contents) of the GitHub App used to authenticate Terraform's GitHub provider |

## Outputs

None.
