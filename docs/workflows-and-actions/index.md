---
sidebar_position: 1
---

# Workflows & actions

slingshot-pipelines ships two kinds of building block:

| Kind | What it is | Called with | Repository |
|------|------------|-------------|------------|
| [Workflows](./workflows/index.md) | Whole jobs or pipelines: [check](./workflows/checks/index.md) a component, [deploy](./workflows/deployment/index.md) it, [release](./workflows/release/index.md) it | `uses:` on a **job** | [`slingshot-pipelines/workflows`](https://github.com/slingshot-pipelines/workflows) |
| [Actions](./actions/index.md) | Small steps: detect changes, parse a deployment sequence, gate a pull request | `uses:` on a **step** | `slingshot-pipelines/action-*` |

Your repository's own workflows, in `.github/workflows/`, are the glue: they decide *when* things run and wire the outputs of one into the inputs of the next. The [Quick start](../quick-start.md) has complete examples, and [Writing a deploy workflow](./deploy-workflows.md) explains the one you have to write per component type.

## Referencing a workflow

Workflows are versioned **per workflow**, with a tag named `<workflow>/v<major>`:

```yaml
uses: slingshot-pipelines/workflows/.github/workflows/check-lambda.yml@check-lambda/v0
```

Pinning to a major version means you receive fixes and compatible changes without editing every repository. Different workflows move independently, so `deploy-terragrunt-infra` can be at `v1` while `check-terragrunt-infra` is at `v0`.

## Singular and plural workflows

Most per-component workflows come in two forms. The singular one (`check-lambda`) takes a single `COMPONENT`. The plural one (`check-lambdas`) takes a JSON list in `COMPONENTS` and runs the singular workflow for each.

The examples in these docs use the singular form inside a `matrix`, which gives one job per changed component:

```yaml
check-lambdas:
  needs: [detect-changes]
  if: ${{ contains(needs.detect-changes.outputs.changed-component-types, '"lambda"') }}
  uses: slingshot-pipelines/workflows/.github/workflows/check-lambda.yml@check-lambda/v0
  strategy:
    matrix:
      COMPONENT: ${{ fromJSON(needs.detect-changes.outputs.changed-components-by-type).lambda }}
  with:
    COMPONENT: ${{ matrix.COMPONENT }}
```

## Where the details live

Each workflow's `workflow_call` block in `.github/workflows/<name>.yml` is the source of truth for its inputs, secrets and outputs, and `docs/<name>/README.md` in the workflows repository tabulates them. Which workflows apply to a component is listed on each [component type's page](../configuring-components/index.md).
