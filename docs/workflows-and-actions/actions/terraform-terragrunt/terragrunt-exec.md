---
sidebar_position: 2
---

# terragrunt/exec

Runs a Terragrunt command, using the versions recorded by [`terragrunt/install`](./terragrunt-install.md). With `pr-comment` set to `true`, it posts the result to the pull request as a single sticky comment: success or failure, a per-unit table of the plan summary (add, change, destroy, and import when present), and the full logs in a collapsible section.

Reference it as:

```yaml
uses: slingshot-pipelines/action-terragrunt/exec@v0
```

## Example

```yaml
- uses: slingshot-pipelines/action-terragrunt/exec@v0
  with:
    working-directory: infra/stacks/dev
    command: stack run plan
    pr-comment: 'true'
```

## Inputs

| Input | Required | Description |
|---|---|---|
| `command` | yes | The command to run |
| `working-directory` | yes | The directory to run the command from |
| `pr-comment` | no | Set to `true` to comment on the PR. Default `"false"` |

## Outputs

None.
