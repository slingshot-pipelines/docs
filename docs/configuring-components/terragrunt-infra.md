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
| Check | [`check-terragrunt-infra`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/check-terragrunt-infra.yml), [`check-terragrunt-infras`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/check-terragrunt-infras.yml) | `COMPONENT`, `TERRAFORM_VERSION` (optional), `TERRAGRUNT_VERSION` (optional), `ALL`, `BUILD_CACHE_KEY`, `BUILD_CACHE_PATH` |
| Deploy | [`deploy-terragrunt-infra`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/deploy-terragrunt-infra.yml) | `COMPONENT`, `ENVIRONMENT`, `TAG`, `TERRAFORM_VERSION` (optional), `TERRAGRUNT_VERSION` (optional), `SLACK_CHANNEL` (optional) |

The plural workflow (`check-*s`, `release-*ies`) takes a JSON list in `COMPONENTS` and runs the singular workflow for each. Workflow inputs and secrets are documented in the [workflows repository](https://github.com/slingshot-pipelines/workflows).

## Using the GitHub provider

Terraform reaches AWS through the role in each stack's `stack.yml`. The plan and apply workflows can likewise give Terraform access to GitHub, so units can use the [`integrations/github`](https://registry.terraform.io/providers/integrations/github/latest/docs#github-app-installation) provider, authenticated as a GitHub App installation.

1. Create a GitHub App for Terraform with only the permissions your resources need, and install it on the organization. Use a dedicated App, not the reader or writer apps.
2. Add these secrets and pass them to the check and deploy workflows (or use `secrets: inherit`):

   | Secret | Value |
   |--------|-------|
   | `TERRAFORM_GITHUB_APP_ID` | The App's ID |
   | `TERRAFORM_GITHUB_APP_INSTALLATION_ID` | The ID of the App's installation on your organization |
   | `TERRAFORM_GITHUB_APP_PRIVATE_KEY` | The contents of the App's private key (PEM), not a path |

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

When `TERRAFORM_GITHUB_APP_ID` is set, the Terragrunt `plan` and `apply` step receives `GITHUB_AUTH_MODE=app`, `GITHUB_APP_ID`, `GITHUB_APP_INSTALLATION_ID`, `GITHUB_APP_PEM_FILE` and `GITHUB_OWNER` (the repository owner, which the provider requires for app authentication). The provider reads these from the environment and creates its own installation tokens, so no credentials are passed to any other step. Without the secrets nothing changes, so existing components are unaffected.
