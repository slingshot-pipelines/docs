---
sidebar_position: 2
---

# parse-sequence

Works out where a component is in its [deployment sequence](../../../concepts.md#how-a-sequence-runs): whether it is finished, and which environment comes next. See [Writing a deploy workflow](../../deploy-workflows.md#3-work-out-where-the-sequence-is).

Reference it as:

```yaml
uses: slingshot-pipelines/action-deployment-sequence/parse-sequence@v0
```

## Example

```yaml
- id: parse-deployment-sequence
  uses: slingshot-pipelines/action-deployment-sequence/parse-sequence@v0
  with:
    COMPONENT: ${{ steps.deployment-info.outputs.COMPONENT }}
    PREVIOUS_ENVIRONMENT: ${{ steps.deployment-info.outputs.ENVIRONMENT }}
```

## Inputs

| Input | Required | Description |
|---|---|---|
| `COMPONENT` | yes |  |
| `PREVIOUS_ENVIRONMENT` | yes | The environment about to be deployed |

## Outputs

| Output | Description |
|---|---|
| `DONE` | `true` when there is no environment after this one |
| `NEXT_ENVIRONMENT` | The environment after this one, if any |
| `ALL_ENVIRONMENTS` | JSON array of every declared environment |
