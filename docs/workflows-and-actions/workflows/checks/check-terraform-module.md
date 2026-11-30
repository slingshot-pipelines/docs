---
sidebar_position: 8
---

# check-terraform-module

Lints a single Terraform module. It resolves the module directory from the component metadata, formats the module, regenerates its docs and commits any changes. Use it to catch module-level issues before the module is tagged and released.

Used for [`terraform-module`](../../../configuring-components/terraform-module.md) components.

Definition: [`check-terraform-module.yml`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/check-terraform-module.yml). Reference it as:

```yaml
uses: slingshot-pipelines/workflows/.github/workflows/check-terraform-module.yml@check-terraform-module/v0
```

## Inputs

| Input | Type | Required | Default | Description |
|---|---|---|---|---|
| `COMPONENT` | string | true |  |  |
| `TERRAFORM_VERSION` | string | false | `"latest"` |  |
| `TERRAGRUNT_VERSION` | string | false | `"latest"` |  |

## Secrets

| Secret | Required | Description |
|---|---|---|
| `WRITER_APP_CLIENT_ID` | false |  |
| `WRITER_APP_PRIVATE_KEY` | false |  |

## Outputs

None.
