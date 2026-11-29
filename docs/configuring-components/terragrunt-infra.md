---
sidebar_position: 8
---

# terragrunt-infra

Terragrunt/Terraform infrastructure, checked on pull requests and deployed through the environment sequence.

## Definition

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/slingshot-pipelines/jsonschemas/main/schemas/component/v1/component.schema.json

component: infra
type: terragrunt-infra
path: infra
```

## Fields

| Field | Required | Description |
|-------|----------|-------------|
| `component` | yes | Name of the component |
| `type` | yes | `terragrunt-infra` |
| `path` | yes | Directory containing the component |
| `deployments` | no | Per-component [environments and sequence](../concepts.md#deployments--environments) |

No other fields are allowed. The schema is [`terragrunt-infra.schema.json`](https://github.com/slingshot-pipelines/jsonschemas/blob/main/schemas/component-types/v1/terragrunt-infra.schema.json).

## Workflows

| Stage | Workflow | Inputs |
|-------|----------|--------|
| Check | [`check-terragrunt-infra`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/check-terragrunt-infra.yml), [`check-terragrunt-infras`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/check-terragrunt-infras.yml) | `COMPONENT`, `TERRAFORM_VERSION`, `TERRAGRUNT_VERSION`, `ALL`, `BUILD_CACHE_KEY`, `BUILD_CACHE_PATH` |
| Deploy | [`deploy-terragrunt-infra`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/deploy-terragrunt-infra.yml) | `COMPONENT`, `ENVIRONMENT`, `TAG`, `TERRAFORM_VERSION`, `TERRAGRUNT_VERSION`, `SLACK_CHANNEL` (optional) |

The plural workflow (`check-*s`, `release-*ies`) takes a JSON list in `COMPONENTS` and runs the singular workflow for each. Workflow inputs and secrets are documented in the [workflows repository](https://github.com/slingshot-pipelines/workflows).

## Using the GitHub provider

Terraform reaches AWS through the role in each stack's `stack.yml`. The plan and apply workflows can likewise give Terraform access to GitHub, so units can use the [`integrations/github`](https://registry.terraform.io/providers/integrations/github/latest/docs) provider.

1. Create a GitHub App for Terraform with only the permissions your resources need, and install it on the organization. Use a dedicated App, not the reader or writer apps.
2. Add its client ID and private key as the secrets `TERRAFORM_GITHUB_APP_CLIENT_ID` and `TERRAFORM_GITHUB_APP_PRIVATE_KEY`, and pass them to the check and deploy workflows (or use `secrets: inherit`).
3. Declare the provider in your units with no arguments:

   ```hcl
   terraform {
     required_providers {
       github = {
         source = "integrations/github"
       }
     }
   }

   provider "github" {}
   ```

When both secrets are set, the workflows mint a short-lived installation token for the repository owner and pass it, as `GITHUB_TOKEN`, together with `GITHUB_OWNER`, only to the Terragrunt `plan` and `apply` step. The provider reads both from the environment. Without the secrets nothing changes, so existing components are unaffected.
