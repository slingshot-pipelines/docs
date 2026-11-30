---
sidebar_position: 6
---

# terraform/lint

Formats and documents Terraform modules. It runs `terraform fmt -recursive`, creates a `README.md` for any module that lacks one, regenerates each module's docs with [terraform-docs](https://github.com/terraform-docs/gh-actions), and commits any changes. Hidden directories are not treated as modules.

If `APP_CLIENT_ID` and `APP_PRIVATE_KEY` are both set, the commit is made as that app instead of the caller.

Reference it as:

```yaml
uses: slingshot-pipelines/action-terraform/lint@v0
```

## Example

```yaml
- uses: slingshot-pipelines/action-terraform/lint@v0
  with:
    MODULES_DIR: modules
```

## Inputs

| Input | Required | Description |
|---|---|---|
| `MODULES_DIR` | yes | The directory to search within for Terraform modules |
| `APP_CLIENT_ID` | no | If specified, git commands will be performed by this app, instead of the caller |
| `APP_PRIVATE_KEY` | no | If specified, git commands will be performed by this app, instead of the caller |

## Outputs

None.
