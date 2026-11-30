---
sidebar_position: 4
---

# promote-prerelease

Promotes a prerelease to a release. Call it after the last environment in the sequence has been deployed, as the final step of a [deploy workflow](../../deploy-workflows.md#5-continue-or-finish).

Reference it as:

```yaml
uses: slingshot-pipelines/action-promote-prerelease@v0
```

## Example

```yaml
- uses: slingshot-pipelines/action-promote-prerelease@v0
  with:
    TAG: ${{ needs.parse-deployment-info.outputs.TAG }}
```

## Inputs

| Input | Required | Description |
|---|---|---|
| `TAG` | yes | The prerelease tag to promote |

## Outputs

None.
