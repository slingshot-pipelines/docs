---
sidebar_position: 3
---

# terragrunt/lint

Formats and validates Terragrunt code. It runs `terragrunt hcl fmt` over the units and stacks, then `terragrunt hcl validate --inputs --strict` over the stacks. If formatting changed any files, it commits them and then fails the run, so the change is visible on the pull request.

If `APP_CLIENT_ID` and `APP_PRIVATE_KEY` are both set, the commit is made as that app instead of the caller.

Reference it as:

```yaml
uses: slingshot-pipelines/action-terragrunt/lint@v0
```

## Example

```yaml
- uses: slingshot-pipelines/action-terragrunt/lint@v0
  with:
    UNITS_DIR: infra/units
    STACKS_DIR: infra/stacks
```

## Inputs

| Input | Required | Description |
|---|---|---|
| `UNITS_DIR` | no | The directory to search within for Terragrunt units |
| `STACKS_DIR` | no | The directory to search within for Terragrunt stacks |
| `APP_CLIENT_ID` | no | If specified, git commands will be performed by this app, instead of the caller |
| `APP_PRIVATE_KEY` | no | If specified, git commands will be performed by this app, instead of the caller |

## Outputs

None.
