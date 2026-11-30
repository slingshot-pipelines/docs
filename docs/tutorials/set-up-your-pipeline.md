---
sidebar_position: 3
---

# Set up your pipeline

This tutorial adds the GitHub workflows that check pull requests and deploy merged changes. It builds on [Set up components](./set-up-components.md), which you must complete first: the workflows read the project and components you described there.

By the end you will have four files in `.github/workflows/`:

| File | Runs when | What it does |
|------|-----------|--------------|
| `pr.yml` | A pull request is opened or updated | Checks the components that changed, and reports one `pr-ready` result |
| `on-push.yml` | A change is merged to `main` | Tags a prerelease and starts the deployment sequence for each changed component |
| `deploy-terragrunt-infra.yml` | A deploy event is dispatched | Deploys `infra` to one environment, then continues the sequence |
| `deploy-lambda.yml` | A deploy event is dispatched | Does the same for `api` |

The examples use the `infra` (`terragrunt-infra`) and `api` (`lambda`) components from the previous tutorial. If you used other types, see [Using other component types](#using-other-component-types).

:::note[Prerequisites]
This tutorial does not cover creating the GitHub App that the pipeline uses to dispatch events, or configuring authentication from GitHub Actions to your cloud account.
:::

## 1. Configure the repository

In the repository's settings, add:

| Kind | Name | Used for |
|------|------|----------|
| Variable | `TERRAFORM_VERSION` | The Terraform version for checks and deploys |
| Variable | `TERRAGRUNT_VERSION` | The Terragrunt version for checks and deploys |
| Secret | `WRITER_APP_CLIENT_ID` | The GitHub App that tags releases and dispatches the next deployment |
| Secret | `WRITER_APP_PRIVATE_KEY` | The private key for that GitHub App |

The two variables are only needed by the Terraform and Terragrunt types. The two secrets are optional: when they are set the workflows act as the GitHub App, and otherwise they fall back to the default `GITHUB_TOKEN`. Set them up for any repository that tags releases or deploys.

## 2. Check pull requests

`pr.yml` has three parts. A `detect-changes` job finds the components that changed. A check job for each component type runs only when a component of that type changed. And a final `pr-ready` job reports a single result.

Create `.github/workflows/pr.yml`:

```yaml
name: pr

on:
  pull_request:

permissions:
  contents: read
  id-token: write
  pull-requests: write

jobs:
  detect-changes:
    runs-on: ubuntu-latest
    outputs:
      changed-component-types: ${{ steps.components-changed.outputs.changed-component-types }}
      changed-components-by-type: ${{ steps.components-changed.outputs.changed-components-by-type }}
    steps:
      - uses: actions/checkout@v6
      - id: components-changed
        uses: slingshot-pipelines/action-components-changed@v1

  # Always run: these check the pipeline's own configuration
  check-components:
    uses: slingshot-pipelines/workflows/.github/workflows/check-components.yml@check-components/v0

  check-github-workflows:
    uses: slingshot-pipelines/workflows/.github/workflows/check-github-workflows.yml@check-github-workflows/v1
    secrets: inherit

  # One check per component type, only when a component of that type changed
  check-infra:
    needs: [detect-changes]
    if: ${{ contains(needs.detect-changes.outputs.changed-component-types, '"terragrunt-infra"') }}
    uses: slingshot-pipelines/workflows/.github/workflows/check-terragrunt-infra.yml@check-terragrunt-infra/v0
    strategy:
      matrix:
        COMPONENT: ${{ fromJSON(needs.detect-changes.outputs.changed-components-by-type).terragrunt-infra }}
    with:
      COMPONENT: ${{ matrix.COMPONENT }}
      TERRAFORM_VERSION: ${{ vars.TERRAFORM_VERSION }}
      TERRAGRUNT_VERSION: ${{ vars.TERRAGRUNT_VERSION }}
    secrets: inherit

  check-lambdas:
    needs: [detect-changes]
    if: ${{ contains(needs.detect-changes.outputs.changed-component-types, '"lambda"') }}
    uses: slingshot-pipelines/workflows/.github/workflows/check-lambda.yml@check-lambda/v0
    strategy:
      matrix:
        COMPONENT: ${{ fromJSON(needs.detect-changes.outputs.changed-components-by-type).lambda }}
    with:
      COMPONENT: ${{ matrix.COMPONENT }}
      TERRAFORM_VERSION: ${{ vars.TERRAFORM_VERSION }}
      TERRAGRUNT_VERSION: ${{ vars.TERRAGRUNT_VERSION }}
    secrets: inherit

  # A single job to require in branch protection
  pr-ready:
    runs-on: ubuntu-latest
    if: ${{ always() }}
    needs: [detect-changes, check-components, check-github-workflows, check-infra, check-lambdas]
    steps:
      - uses: slingshot-pipelines/action-pr-ready@v0
        with:
          NEEDS: ${{ toJSON(needs) }}
```

How the pieces fit:

- `detect-changes` outputs `changed-component-types`, a JSON array such as `["lambda"]`, and `changed-components-by-type`, a JSON object mapping each type to its changed components. Both come from the `path` of each component.
- Each check job's `if` tests whether its type is in that array. When it is not, the job is skipped, so a change that only touches `api/` does not plan the infrastructure.
- The `matrix` runs one job per changed component of that type. This works for any number of components.
- `permissions` grants what the called workflows ask for. A reusable workflow cannot be given fewer permissions than it declares.
- `pr-ready` runs with `always()`, so it reports even when an earlier job fails. It lists every other job in `needs`, so add a job to that list when you add one to the workflow.

Which check workflow applies to a type is listed on each [component type's page](../configuring-components/index.md#types-of-components).

## 3. Start deployments on merge

`on-push.yml` runs when a change lands on `main`. For each changed component it calls `deploy-sequence-start`, which tags a prerelease and dispatches a deploy event for the first environment in the sequence from `.components/info.yml`. It does not deploy anything itself.

Create `.github/workflows/on-push.yml`:

```yaml
name: on-push

on:
  push:
    branches: [main]

permissions:
  contents: write
  pull-requests: write
  id-token: write

concurrency:
  group: ${{ github.workflow }}
  cancel-in-progress: false

jobs:
  detect-changes:
    runs-on: ubuntu-latest
    outputs:
      changed-component-types: ${{ steps.components-changed.outputs.changed-component-types }}
      changed-components-by-type: ${{ steps.components-changed.outputs.changed-components-by-type }}
    steps:
      - uses: actions/checkout@v6
      - id: components-changed
        uses: slingshot-pipelines/action-components-changed@v1

  start-infra:
    needs: [detect-changes]
    if: ${{ contains(needs.detect-changes.outputs.changed-component-types, '"terragrunt-infra"') }}
    uses: slingshot-pipelines/workflows/.github/workflows/deploy-sequence-start.yml@deploy-sequence-start/v0
    strategy:
      matrix:
        COMPONENT: ${{ fromJSON(needs.detect-changes.outputs.changed-components-by-type).terragrunt-infra }}
    with:
      COMPONENT: ${{ matrix.COMPONENT }}
    secrets:
      WRITER_APP_CLIENT_ID: ${{ secrets.WRITER_APP_CLIENT_ID }}
      WRITER_APP_PRIVATE_KEY: ${{ secrets.WRITER_APP_PRIVATE_KEY }}

  start-lambdas:
    needs: [detect-changes]
    if: ${{ contains(needs.detect-changes.outputs.changed-component-types, '"lambda"') }}
    uses: slingshot-pipelines/workflows/.github/workflows/deploy-sequence-start.yml@deploy-sequence-start/v0
    strategy:
      matrix:
        COMPONENT: ${{ fromJSON(needs.detect-changes.outputs.changed-components-by-type).lambda }}
    with:
      COMPONENT: ${{ matrix.COMPONENT }}
    secrets:
      WRITER_APP_CLIENT_ID: ${{ secrets.WRITER_APP_CLIENT_ID }}
      WRITER_APP_PRIVATE_KEY: ${{ secrets.WRITER_APP_PRIVATE_KEY }}
```

`cancel-in-progress: false` makes two merges in quick succession queue rather than cancel each other.

## 4. Deploy each component type

The workflow that deploys to one environment is yours to write, with one file for each component type. Each listens for `deploy-<type>-<environment>` events, one for every environment in your sequence. After a successful deploy it dispatches the next environment, or, after the last, promotes the prerelease to a release.

Create `.github/workflows/deploy-terragrunt-infra.yml`:

```yaml
name: deploy (terragrunt-infra)

run-name: Deploy ${{ github.event.client_payload.tag || inputs.TAG }} to ${{ github.event.client_payload.environment || inputs.ENVIRONMENT }}

on:
  repository_dispatch:
    types:
      - deploy-terragrunt-infra-dev
      - deploy-terragrunt-infra-prd

  workflow_dispatch:
    inputs:
      COMPONENT:
        description: component
        required: true
        type: string
      ENVIRONMENT:
        description: environment
        required: true
        type: string
      TAG:
        description: tag
        required: true
        type: string
      DISPATCH_NEXT:
        description: dispatch next on success?
        required: true
        type: boolean
        default: false

permissions:
  contents: write
  pull-requests: write
  id-token: write

concurrency:
  group: ${{ github.workflow }}
  cancel-in-progress: false

jobs:
  parse-deployment-info:
    runs-on: ubuntu-latest
    outputs:
      COMPONENT: ${{ steps.deployment-info.outputs.COMPONENT }}
      ENVIRONMENT: ${{ steps.deployment-info.outputs.ENVIRONMENT }}
      TAG: ${{ steps.deployment-info.outputs.TAG }}
      SEQUENCE_DONE: ${{ steps.parse-deployment-sequence.outputs.DONE }}
      NEXT_ENVIRONMENT: ${{ steps.parse-deployment-sequence.outputs.NEXT_ENVIRONMENT }}
    steps:
      - uses: actions/checkout@v6
      - name: Parse repository_dispatch payload
        id: parse-dispatch-event
        if: github.event_name == 'repository_dispatch'
        uses: slingshot-pipelines/action-deployment-sequence/parse-dispatch-event@v0
        with:
          CLIENT_PAYLOAD: ${{ toJSON(github.event.client_payload) }}
      - name: Consolidate deployment info
        id: deployment-info
        env:
          COMPONENT: ${{ steps.parse-dispatch-event.outputs.COMPONENT || inputs.COMPONENT }}
          ENVIRONMENT: ${{ steps.parse-dispatch-event.outputs.ENVIRONMENT || inputs.ENVIRONMENT }}
          TAG: ${{ steps.parse-dispatch-event.outputs.TAG || inputs.TAG }}
        run: |
          {
            echo "COMPONENT=$COMPONENT"
            echo "ENVIRONMENT=$ENVIRONMENT"
            echo "TAG=$TAG"
          } | tee -a "$GITHUB_OUTPUT"
      - name: Parse deployment sequence
        id: parse-deployment-sequence
        uses: slingshot-pipelines/action-deployment-sequence/parse-sequence@v0
        with:
          COMPONENT: ${{ steps.deployment-info.outputs.COMPONENT }}
          PREVIOUS_ENVIRONMENT: ${{ steps.deployment-info.outputs.ENVIRONMENT }}

  deploy:
    needs: [parse-deployment-info]
    uses: slingshot-pipelines/workflows/.github/workflows/deploy-terragrunt-infra.yml@deploy-terragrunt-infra/v1
    with:
      COMPONENT: ${{ needs.parse-deployment-info.outputs.COMPONENT }}
      ENVIRONMENT: ${{ needs.parse-deployment-info.outputs.ENVIRONMENT }}
      TAG: ${{ needs.parse-deployment-info.outputs.TAG }}
      TERRAFORM_VERSION: ${{ vars.TERRAFORM_VERSION }}
      TERRAGRUNT_VERSION: ${{ vars.TERRAGRUNT_VERSION }}
    secrets: inherit

  # After the last environment, promote the prerelease to a release
  release:
    needs: [parse-deployment-info, deploy]
    if: ${{ needs.parse-deployment-info.outputs.SEQUENCE_DONE == 'true' }}
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: slingshot-pipelines/action-promote-prerelease@v0
        with:
          TAG: ${{ needs.parse-deployment-info.outputs.TAG }}

  # Otherwise, deploy the next environment. A manual run only continues
  # the sequence when DISPATCH_NEXT is true.
  dispatch-next:
    needs: [parse-deployment-info, deploy]
    if: ${{ needs.parse-deployment-info.outputs.SEQUENCE_DONE == 'false' && !(github.event_name == 'workflow_dispatch' && inputs.DISPATCH_NEXT == false) }}
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
        with:
          ref: ${{ needs.parse-deployment-info.outputs.TAG }}
      - uses: slingshot-pipelines/action-deployment-sequence/dispatch-next@v0
        with:
          COMPONENT: ${{ needs.parse-deployment-info.outputs.COMPONENT }}
          TAG: ${{ needs.parse-deployment-info.outputs.TAG }}
          NEXT_ENVIRONMENT: ${{ needs.parse-deployment-info.outputs.NEXT_ENVIRONMENT }}
```

Then create `.github/workflows/deploy-lambda.yml` for the lambda. It is a copy of the file above with the type changed, in four places:

1. the `name`: `deploy (lambda)`
2. the event types: `deploy-lambda-dev` and `deploy-lambda-prd`
3. the reusable workflow in the `deploy` job: `deploy-lambda.yml@deploy-lambda/v1`
4. the file name: `deploy-lambda.yml`

Everything else, including the `with:` inputs, stays the same, because `deploy-lambda` takes the same inputs. It also accepts an optional `SLACK_CHANNEL` to announce results.

```yaml
  deploy:
    needs: [parse-deployment-info]
    uses: slingshot-pipelines/workflows/.github/workflows/deploy-lambda.yml@deploy-lambda/v1
    with:
      COMPONENT: ${{ needs.parse-deployment-info.outputs.COMPONENT }}
      ENVIRONMENT: ${{ needs.parse-deployment-info.outputs.ENVIRONMENT }}
      TAG: ${{ needs.parse-deployment-info.outputs.TAG }}
      TERRAFORM_VERSION: ${{ vars.TERRAFORM_VERSION }}
      TERRAGRUNT_VERSION: ${{ vars.TERRAGRUNT_VERSION }}
    secrets: inherit
```

The event types must match the environments in `.components/info.yml`. If you later add an environment to the sequence, add its event to every deploy workflow, or the sequence stops before it. See [Add an environment](./add-an-environment.md). For a line-by-line explanation of this file, see [Writing a deploy workflow](../workflows-and-actions/deploy-workflows.md).

## 5. Require the `pr-ready` check

In the repository's settings, add a branch protection rule or ruleset for `main` that requires the `pr-ready` status check to pass before merging. Requiring this one check, rather than each individual job, means you do not have to update the rule when you add a component type.

## 6. Try it

1. Commit the four workflow files on a branch and open a pull request. The workflows themselves are not components, so expect `check-components` and `check-github-workflows` to run, and `pr-ready` to report.
2. In the same or another pull request, change a file under `api/`. Only `check-lambdas` runs, and `check-infra` is skipped.
3. Merge. `on-push` runs `start-lambdas`, which creates a prerelease tag `api/v<version>` and dispatches `deploy-lambda-dev`.
4. Open the **Actions** tab. The `deploy (lambda)` run deploys the tag to `dev`, then dispatches `deploy-lambda-prd`. After `prd` succeeds, the prerelease is promoted to a release.

To deploy a specific tag by hand, for example to retry or to skip ahead, run the deploy workflow from the **Actions** tab with a `COMPONENT`, `ENVIRONMENT` and `TAG`. See [Manual deploys](../concepts.md#manual-deploys).

## Using other component types

The pattern is the same for every type. For each type in your project:

- add a check job to `pr.yml`, and to the `needs` of `pr-ready`
- if the type deploys (`lambda`, `s3-website`, `terragrunt-infra`), add a start job to `on-push.yml` and a `deploy-<type>.yml` workflow
- if the type is released rather than deployed (`library`, `terraform-module`, `terraform-modules`), call its `release-*` workflow from `on-push.yml` instead, with no deploy workflow

Types like `github-action` and `json-schemas` have a check only. Each [component type's page](../configuring-components/index.md#types-of-components) lists its workflows and their inputs.

## Troubleshooting

| Symptom | Likely cause |
|---------|--------------|
| A check job is skipped for a component you changed | The `path` in the component's `info.yml` does not cover the file you changed, or the `if` tests the wrong type name |
| The first deployment runs but the sequence stops | The next environment has no `repository_dispatch` event in the deploy workflow, or the first deployment failed |
| A deploy workflow never starts | Its `types` do not include `deploy-<type>-<environment>` for the first environment in the sequence |
| `pr-ready` fails although the changed components passed | A job in its `needs` list failed, for example `check-components` |
