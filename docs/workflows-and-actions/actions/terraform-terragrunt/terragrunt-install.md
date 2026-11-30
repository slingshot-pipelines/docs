---
sidebar_position: 1
---

# terragrunt/install

Installs Terraform and Terragrunt, and records the installed versions in the environment (`TG_INSTALL_TG_VERSION` and `TG_INSTALL_TF_PATH`) so later steps, such as [`terragrunt/exec`](./terragrunt-exec.md), use the same ones. If those variables are already set, the matching install is skipped.

Reference it as:

```yaml
uses: slingshot-pipelines/action-terragrunt/install@v0
```

## Example

```yaml
- uses: slingshot-pipelines/action-terragrunt/install@v0
  with:
    TERRAFORM_VERSION: latest
    TERRAGRUNT_VERSION: latest
```

## Inputs

| Input | Required | Description |
|---|---|---|
| `TERRAFORM_VERSION` | no | Terraform version. Default `"latest"` |
| `TERRAGRUNT_VERSION` | no | Terragrunt version. Default `"latest"` |

## Outputs

None.
