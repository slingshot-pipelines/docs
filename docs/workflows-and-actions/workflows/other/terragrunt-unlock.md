---
sidebar_position: 3
---

# terragrunt-unlock

Manually removes a stuck Terragrunt state lock for a stack and unit. It assumes the AWS role for the target stack, then deletes the lockfile from the S3 state bucket.

This is a recovery tool: run it by hand when an interrupted run left a lock that blocks later plan or apply operations.

Definition: [`terragrunt-unlock.yml`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/terragrunt-unlock.yml). Reference it as:

```yaml
uses: slingshot-pipelines/workflows/.github/workflows/terragrunt-unlock.yml@terragrunt-unlock/v0
```

## Inputs

| Input | Type | Required | Default | Description |
|---|---|---|---|---|
| `COMPONENT` | string | true |  | component: |
| `STACK` | string | true |  | stack: |
| `UNIT` | string | true |  | unit: |

## Secrets

None.

## Outputs

None.
