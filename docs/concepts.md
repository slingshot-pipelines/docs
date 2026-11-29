---
sidebar_position: 3
---

# Concepts

slingshot-pipelines is built on four ideas: a **project** contains **components**, and components are deployed to **environments** in the order given by a **deployment sequence**. This page explains each one. The field-by-field reference for components is in [Configuring components](./configuring-components/index.md).

## Projects

A project is a repository as a whole. Each repository has exactly one project, defined in `.components/info.yml`. It holds the project's name and, optionally, the environments it deploys to and the order they are deployed in.

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/slingshot-pipelines/jsonschemas/main/schemas/project/v1/project.schema.json

project: platform
description: Shared platform infrastructure

deployments:
  environments:
    dev: {}
    prd: {}

  sequence:
    - environment: dev
    - environment: prd
```

A repository that only needs checks and no deployments can use a minimal file:

```yaml
project: jsonschemas
```

| Field | Required | Description |
|-------|----------|-------------|
| `project` | yes | Project name. Typically matches the repository name |
| `description` | no | Description of the project |
| `deployments` | no | The environments the project deploys to and the order they are deployed in. See [Deployments & environments](#deployments--environments) |

The project schema is the source of truth: [`project.schema.json`](https://github.com/slingshot-pipelines/jsonschemas/blob/main/schemas/project/v1/project.schema.json). Add the `yaml-language-server` modeline shown above for autocompletion and validation in your editor.

## Components

A component is a unit inside a project that the pipelines know how to check and deploy: a Lambda function, a Terragrunt infrastructure root, a library, a static website, and so on. A project can contain any number of components. Each one lives in its own file, `.components/<name>/info.yml`, and points at a directory of the repository:

```yaml
component: infra
type: terragrunt-infra
path: infra
```

Two fields do most of the work:

- **`type`** decides what the component is, which other fields it accepts, and which check, deploy and release workflows apply to it.
- **`path`** decides what counts as a change. A commit that touches files under `path` marks the component as *changed*, and only changed components are checked on a pull request or deployed on merge.

See [Configuring components](./configuring-components/index.md) for every type and the fields it accepts.

## Deployments & environments

An **environment** is a named place a component is deployed to, such as `dev`, `stg` or `prd`. A **deployment sequence** puts environments in order, so that a change is deployed to each one in turn.

### Environments

Environments are declared in the `deployments` block of `.components/info.yml`. Each one is a name mapped to a settings object. No settings are supported yet, so the value is always `{}`.

```yaml
deployments:
  environments:
    dev: {}
    stg: {}
    prd: {}
```

An environment has no behaviour of its own. It is a name that is passed through the pipeline as the `ENVIRONMENT` input of a deploy workflow, and it is up to the component type to map that name to something real. For example, `deploy-terragrunt-infra` passes it to Terragrunt as the stack to apply (`STACK`), so a Terragrunt component needs a stack named after each environment.

Components of type `lambda`, `s3-website` and `terragrunt-infra` can also declare their own `deployments` block. Other types are not deployed, so they do not accept one.

### The deployment sequence

The `sequence` lists environment names in the order they are deployed. Each step triggers the next one when it succeeds. Both `environments` and `sequence` are required whenever `deployments` is present.

```yaml
deployments:
  environments:
    dev: {}
    stg: {}
    prd: {}

  sequence:
    - environment: dev
    - environment: stg
    - environment: prd
```

| Field | Required | Description |
|-------|----------|-------------|
| `sequence[].environment` | yes | The environment deployed to in this step |
| `sequence[].manual` | no | If `true`, deployment to the next environment is not triggered automatically |

A few things to know:

- An environment can be declared without being in the sequence. It is then never deployed automatically, but can still be deployed with a [manual deploy](#manual-deploys).
- An empty sequence means there is nothing to deploy to. The release is created straight away as a full release rather than a prerelease.
- The `manual` flag is accepted by the schema, but the `parse-sequence` action in `action-deployment-sequence` does not read it. Honouring it is up to your deploy workflow, which would need to skip `dispatch-next` for a step marked `manual`.

### How a sequence runs

1. A merge to `main` runs `on-push.yml`, which calls the `deploy-sequence-start` workflow for each changed component.
2. `deploy-sequence-start` reads the sequence, tags the commit with the next version (`<component>/v<version>`) as a **prerelease**, and dispatches a deploy event for the **first** environment.
3. The component's deploy workflow receives that event, deploys the tag to that environment, and asks the sequence what comes next.
4. If there is a next environment, the `dispatch-next` action sends a `repository_dispatch` event for it, and steps 3 and 4 repeat.
5. When there is no next environment (`DONE` is `true`), the prerelease is promoted to a release.

If any deployment fails, the sequence stops there: no event is dispatched for the next environment and the prerelease is not promoted. Deploy workflows run against the release tag, not the branch head, so every environment gets exactly the same revision.

The per-environment deploy workflow is yours to write, one file per component type. See [Writing a deploy workflow](./workflows-and-actions/deploy-workflows.md).

### Manual deploys

Deploy workflows also support `workflow_dispatch`, so you can deploy a specific tag to a specific environment.

| Input | Meaning |
|-------|---------|
| `COMPONENT` | Component to deploy |
| `ENVIRONMENT` | Target environment |
| `TAG` | Release tag to deploy |
| `DISPATCH_NEXT` | Continue to the next environment in the sequence on success? |

To walk through adding an environment, see the [tutorial](./tutorials/add-an-environment.md).
