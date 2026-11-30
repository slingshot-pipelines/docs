---
sidebar_position: 2
---

# deploy-lambda

Builds and deploys a Lambda component end to end. It compiles the source executable, caches the build output, then delegates to [`deploy-terragrunt-infra`](./deploy-terragrunt-infra.md) to apply the component's Terragrunt stacks with the cached artifacts available. It ships the function code and its supporting infrastructure together.

Used for [`lambda`](../../../configuring-components/lambda.md) components.

Definition: [`deploy-lambda.yml`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/deploy-lambda.yml). Reference it as:

```yaml
uses: slingshot-pipelines/workflows/.github/workflows/deploy-lambda.yml@deploy-lambda/v1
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
| `SLACK_BOT_TOKEN` | false | If set (along with the SLACK_CHANNEL input), a Slack message announcing the deployment result will be sent |
| `WRITER_APP_CLIENT_ID` | false |  |
| `WRITER_APP_PRIVATE_KEY` | false |  |

## Outputs

None.
