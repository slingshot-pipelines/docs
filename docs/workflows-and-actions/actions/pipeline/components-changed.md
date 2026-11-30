---
sidebar_position: 1
---

# components-changed

Detects which components changed, so a pull request or push runs only the checks it needs. It is used by the `detect-changes` job in your workflows.

`changed-component-types` is a JSON array and `changed-components-by-type` is a JSON object mapping each type to its components. Use them to gate and fan out jobs:

```yaml
- id: components-changed
  uses: slingshot-pipelines/action-components-changed@v1

# elsewhere, gate a job on a component type:
if: ${{ contains(needs.detect-changes.outputs.changed-component-types, '"lambda"') }}
```

Reference it as:

```yaml
uses: slingshot-pipelines/action-components-changed@v1
```

## Inputs

| Input | Required | Description |
|---|---|---|
| `all` | no |  |

## Outputs

| Output | Description |
|---|---|
| `changed-component-types` | JSON array of the component types that changed |
| `changed-components-by-type` | JSON object of the changed components of each type |
