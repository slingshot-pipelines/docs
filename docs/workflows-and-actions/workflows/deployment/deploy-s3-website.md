---
sidebar_position: 3
---

# deploy-s3-website

Builds and deploys a static website component to S3 and CloudFront, entirely through its infrastructure. It builds the site (`make build`) with the environment-specific variables from `deployments/<environment>/deployment.yml`, caches the build output, then applies the Terragrunt stacks in `subpaths.infra` for the environment, with the build output available to them. The infrastructure uploads the files to the S3 bucket and invalidates the CloudFront cache when they change (see the [terraform-s3-website](https://github.com/slingshot-pipelines/terraform-s3-website) module), so the site can never be deployed before its infrastructure exists.

The component must declare `subpaths`: the site is built in `subpaths.src`, the output of `subpaths.build` is made available to Terraform, and `subpaths.infra` holds the Terragrunt `units` and `stacks`.

Used for [`s3-website`](../../../configuring-components/s3-website.md) components.

Definition: [`deploy-s3-website.yml`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/deploy-s3-website.yml). Reference it as:

```yaml
uses: slingshot-pipelines/workflows/.github/workflows/deploy-s3-website.yml@deploy-s3-website/v2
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

## Outputs

None.
