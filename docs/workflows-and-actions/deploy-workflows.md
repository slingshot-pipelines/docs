---
sidebar_position: 4
---

# Writing a deploy workflow

`deploy-sequence-start` is a reusable workflow, but the per-environment deploy workflow is **yours**: one file per component type in `.github/workflows/`, for example `deploy-terragrunt-infra.yml` or `deploy-lambda.yml`. It is the glue between the events the [deployment sequence](../concepts.md#how-a-sequence-runs) dispatches and the reusable `deploy-<type>` workflow. The [Quick start](../quick-start.md#deploy-a-component-type) has a complete, working `deploy-terragrunt-infra.yml`. This page explains what each part of it does.

A deploy workflow should do five things.

## 1. Listen for one event per environment

The `dispatch-next` action names events `deploy-<component-type>-<environment>`, so the workflow's `repository_dispatch` types must list every environment that component type is deployed to. Adding an environment to the sequence without adding its event here means the sequence stops before it.

```yaml
on:
  repository_dispatch:
    types:
      - deploy-terragrunt-infra-dev
      - deploy-terragrunt-infra-stg
      - deploy-terragrunt-infra-prd
  workflow_dispatch:
    inputs:
      COMPONENT: { required: true, type: string }
      ENVIRONMENT: { required: true, type: string }
      TAG: { required: true, type: string }
      DISPATCH_NEXT: { required: true, type: boolean, default: false }
```

## 2. Read the payload

The event's `client_payload` carries four fields: `component`, `component-type`, `environment` and `tag`. The `parse-dispatch-event` action turns them into the outputs `COMPONENT`, `COMPONENT_TYPE`, `ENVIRONMENT` and `TAG`. Fall back to the `workflow_dispatch` inputs when the run was started by hand.

## 3. Work out where the sequence is

The `parse-sequence` action takes the component and the `PREVIOUS_ENVIRONMENT` (the environment about to be deployed) and outputs:

| Output | Meaning |
|--------|---------|
| `NEXT_ENVIRONMENT` | The environment after this one, if any |
| `DONE` | `true` when there is no environment after this one |
| `ALL_ENVIRONMENTS` | JSON array of every declared environment |

## 4. Deploy the tag

Call the reusable `deploy-<type>` workflow with `COMPONENT`, `ENVIRONMENT` and `TAG`, plus the inputs that type needs (for Terragrunt types, optionally `TERRAFORM_VERSION` and `TERRAGRUNT_VERSION`, which default to `latest`). Each [component type](../configuring-components/index.md) lists its inputs.

## 5. Continue or finish

After a successful deploy:

- If `DONE` is `false`, call `dispatch-next` with the `COMPONENT`, `TAG` and `NEXT_ENVIRONMENT`.
- If `DONE` is `true`, promote the prerelease with `action-promote-prerelease`.

On a manual run, only continue the sequence when `DISPATCH_NEXT` is `true`.

## Practical notes

- Set `concurrency` on the workflow with `cancel-in-progress: false`, so that two deployments of the same component queue rather than overlap or cancel each other.
- `dispatch-next` accepts an optional `GITHUB_TOKEN` input, which `deploy-sequence-start` fills with a writer app token when the `WRITER_APP_CLIENT_ID` and `WRITER_APP_PRIVATE_KEY` secrets are set, falling back to the default token.
- To support another component type, copy the workflow and change the type in the file name, the event names and the reusable workflow it calls.
