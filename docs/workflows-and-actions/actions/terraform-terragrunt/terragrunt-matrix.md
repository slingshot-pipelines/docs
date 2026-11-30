---
sidebar_position: 4
---

# terragrunt/matrix

Builds the list of Terragrunt stacks to plan or apply. Each directory directly under `STACKS_DIR` is a stack. A stack is changed if files under it changed, and **every** stack is changed if anything under `UNITS_DIR` changed, since units are shared. Set `TRIGGER_ALL` to `true` to skip change detection and mark every stack as changed.

Reference it as:

```yaml
uses: slingshot-pipelines/action-terragrunt/matrix@v0
```

## Example

```yaml
- id: matrix
  uses: slingshot-pipelines/action-terragrunt/matrix@v0
  with:
    UNITS_DIR: infra/units
    STACKS_DIR: infra/stacks
```

## Inputs

| Input | Required | Description |
|---|---|---|
| `UNITS_DIR` | yes | Units directory |
| `STACKS_DIR` | yes | Stacks directory |
| `TRIGGER_ALL` | no | If `'true'`, skips change detection and marks all stacks as changed. Default `"false"` |

## Outputs

| Output | Description |
|---|---|
| `STACKS` | JSON array of all changed stacks |
