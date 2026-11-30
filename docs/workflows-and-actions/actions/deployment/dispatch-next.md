---
sidebar_position: 3
---

# dispatch-next

Dispatches the deploy event for the next environment in the sequence, named `deploy-<component-type>-<environment>`. Call it after a successful deploy when `parse-sequence` reports `DONE` is `false`.

`GITHUB_TOKEN` is optional: [`deploy-sequence-start`](../../workflows/deployment/deploy-sequence-start.md) fills it with a writer app token when the `WRITER_APP_CLIENT_ID` and `WRITER_APP_PRIVATE_KEY` secrets are set, falling back to the default token.

Reference it as:

```yaml
uses: slingshot-pipelines/action-deployment-sequence/dispatch-next@v0
```

## Example

```yaml
- uses: slingshot-pipelines/action-deployment-sequence/dispatch-next@v0
  with:
    COMPONENT: ${{ needs.parse-deployment-info.outputs.COMPONENT }}
    TAG: ${{ needs.parse-deployment-info.outputs.TAG }}
    NEXT_ENVIRONMENT: ${{ needs.parse-deployment-info.outputs.NEXT_ENVIRONMENT }}
```

## Inputs

| Input | Required | Description |
|---|---|---|
| `COMPONENT` | yes |  |
| `TAG` | yes |  |
| `NEXT_ENVIRONMENT` | yes |  |
| `GITHUB_TOKEN` | no |  |

## Outputs

None.
