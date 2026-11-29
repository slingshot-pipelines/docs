---
sidebar_position: 3
---

# Actions

Actions are small steps you use inside a job with `uses:`. Each lives in its own repository named `slingshot-pipelines/action-<name>` and is versioned with a major-version tag such as `@v0`.

| Action | Version | Inputs | Outputs | Purpose |
|--------|---------|--------|---------|---------|
| `slingshot-pipelines/action-components-changed` | `v1` | `all` (optional) | `changed-component-types`, `changed-components-by-type` | Detect which components changed. Used by the `detect-changes` job |
| `slingshot-pipelines/action-pr-ready` | `v0` | `NEEDS` (JSON of the job's `needs`) | n/a | Single pass/fail gate summarising the pull request checks |
| `slingshot-pipelines/action-promote-prerelease` | `v0` | `TAG` | n/a | Promote a prerelease to a release |
| `slingshot-pipelines/action-deployment-sequence/parse-dispatch-event` | `v0` | `CLIENT_PAYLOAD` | `COMPONENT`, `COMPONENT_TYPE`, `ENVIRONMENT`, `TAG` | Read a deploy `repository_dispatch` payload |
| `slingshot-pipelines/action-deployment-sequence/parse-sequence` | `v0` | `COMPONENT`, `PREVIOUS_ENVIRONMENT` | `DONE`, `NEXT_ENVIRONMENT`, `ALL_ENVIRONMENTS` | Work out whether the sequence is finished and what comes next |
| `slingshot-pipelines/action-deployment-sequence/dispatch-next` | `v0` | `COMPONENT`, `TAG`, `NEXT_ENVIRONMENT`, `GITHUB_TOKEN` (optional) | n/a | Dispatch the next environment's deploy event |

## Detecting changes

`action-components-changed` outputs which component types changed (`changed-component-types`, a JSON array) and which components of each type (`changed-components-by-type`, a JSON object). The pull request and push workflows use them to run only what is needed:

```yaml
if: ${{ contains(needs.detect-changes.outputs.changed-component-types, '"lambda"') }}
```

## The `pr-ready` gate

`action-pr-ready` takes the job's `needs` as JSON and summarises them into one result. Require this one check in branch protection instead of listing every individual check.

## The deployment sequence actions

The three `action-deployment-sequence` actions are the pieces of a deploy workflow. See [Writing a deploy workflow](./deploy-workflows.md) for how they fit together.
