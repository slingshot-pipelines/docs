---
sidebar_position: 9
---

# check-terraform-modules

Lints a directory of reusable Terraform modules. It resolves the modules directory from the component metadata and runs formatting, validation and other static checks via the `tf-modules-lint` action. Use it to catch module-level issues before the modules are tagged and released.

Used for [`terraform-modules`](../../../configuring-components/terraform-modules.md) components.

Definition: [`check-terraform-modules.yml`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/check-terraform-modules.yml). Reference it as:

```yaml
uses: slingshot-pipelines/workflows/.github/workflows/check-terraform-modules.yml@check-terraform-modules/v0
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
