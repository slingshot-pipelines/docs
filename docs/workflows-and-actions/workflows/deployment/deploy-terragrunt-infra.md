---
sidebar_position: 4
---

# deploy-terragrunt-infra

Applies a component's Terragrunt infrastructure changes for an environment. It detects which stacks changed (or applies all of them when `ALL` is set), then runs [`terragrunt-apply`](../other/terragrunt-apply.md) on each affected stack in parallel. Optionally restores a build cache, so pre-built artifacts such as Lambda binaries are available during apply.

Used for [`terragrunt-infra`](../../../configuring-components/terragrunt-infra.md) components.

Definition: [`deploy-terragrunt-infra.yml`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/deploy-terragrunt-infra.yml). Reference it as:

```yaml
uses: slingshot-pipelines/workflows/.github/workflows/deploy-terragrunt-infra.yml@deploy-terragrunt-infra/v1
```

## Inputs

| Input | Type | Required | Default | Description |
|---|---|---|---|---|
| `COMPONENT` | string | true |  |  |
| `ENVIRONMENT` | string | true |  |  |
| `SLACK_CHANNEL` | string | false |  | If set (along with the SLACK_BOT_TOKEN secret), a Slack message announcing the deployment result will be sent to this channel |
| `TAG` | string | true |  |  |
| `TERRAFORM_VERSION` | string | false | `"latest"` |  |
| `TERRAGRUNT_VERSION` | string | false | `"latest"` |  |

## Secrets

| Secret | Required | Description |
|---|---|---|
| `READER_APP_CLIENT_ID` | false |  |
| `READER_APP_PRIVATE_KEY` | false |  |
| `SLACK_BOT_TOKEN` | false | If set (along with the SLACK_CHANNEL input), a Slack message announcing the deployment result will be sent |
| `TERRAFORM_GITHUB_APP_ID` | false |  |
| `TERRAFORM_GITHUB_APP_INSTALLATION_ID` | false |  |
| `TERRAFORM_GITHUB_APP_PRIVATE_KEY` | false |  |

## Outputs

None.
