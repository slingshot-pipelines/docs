---
sidebar_position: 2
---

# pr-ready

A single pass/fail gate that summarises the pull request checks. It takes the job's `needs` as JSON and reduces them to one result, so you can require this one check in branch protection instead of listing every individual check.

Reference it as:

```yaml
uses: slingshot-pipelines/action-pr-ready@v0
```

## Example

```yaml
pr-ready:
  runs-on: ubuntu-latest
  if: ${{ always() }}
  needs: [detect-changes, check-infra, check-lambdas]
  steps:
    - uses: slingshot-pipelines/action-pr-ready@v0
      with:
        NEEDS: ${{ toJSON(needs) }}
```

## Inputs

| Input | Required | Description |
|---|---|---|
| `NEEDS` | yes | JSON of the job's `needs` |

## Outputs

None.
