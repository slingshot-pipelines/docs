---
sidebar_position: 2
---

# Set up components

This tutorial configures the `.components` directory of a repository: the project file, and one file for each component. It is the first of two tutorials. The second, [Set up your pipeline](./set-up-your-pipeline.md), adds the GitHub workflows that use what you build here, so do this one first.

By the end you will have a repository that describes:

- a **project**, `my-project`, deployed to `dev` and then `prd`
- a **`terragrunt-infra` component**, `infra`, for the shared infrastructure
- a **`lambda` component**, `api`, for a function

For the ideas behind these files, see [Concepts](../concepts.md).

## Before you start

You need a repository with some content for the components to point at.

:::tip[Your components will probably differ]
The `infra` and `api` components here are examples. Your repository likely contains different kinds of components, with different fields. Use this tutorial for the overall shape, then look up each of your components in [Configuring components](../configuring-components/index.md). It has one page per type, listing the fields it requires and accepts, such as [`lambda`](../configuring-components/lambda.md), [`library`](../configuring-components/library.md), [`s3-website`](../configuring-components/s3-website.md) and [`terragrunt-infra`](../configuring-components/terragrunt-infra.md).
:::

The examples assume this layout. The directories are the ones the components will reference by `path`:

```text
.
├── infra/            # Terragrunt configuration
└── api/              # A Lambda function written in Go
    ├── src/
    ├── build/
    └── infra/
```

If your repository looks different, change the `path` values below to match, and pick the [component types](../configuring-components/index.md#types-of-components) that fit what you have. You can also start with only one component.

## 1. Create the `.components` directory

Create a `.components` directory at the root of the repository. It contains one project file and one directory for each component:

```text
.components/
├── info.yml          # the project
├── infra/
│   └── info.yml      # the infra component
└── api/
    └── info.yml      # the api component
```

Every file is named `info.yml`. Each component's file must be at `.components/<name>/info.yml`, one directory down. The `check-components` workflow only validates component files at that depth.

## 2. Describe the project

Create `.components/info.yml`:

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/slingshot-pipelines/jsonschemas/main/schemas/project/v1/project.schema.json

project: my-project
description: An example project

deployments:
  environments:
    dev: {}
    prd: {}

  sequence:
    - environment: dev
    - environment: prd
```

- `project` is the only required field. It usually matches the repository name.
- `deployments.environments` declares the environments you deploy to. Each is a name mapped to `{}`, because environments have no settings yet.
- `deployments.sequence` is the order they are deployed in. Each deployment, when it succeeds, triggers the next. Here, a change is deployed to `dev`, then `prd`.

The environment names are passed through the pipeline as the `ENVIRONMENT` of each deploy. It is up to each component type to turn that name into something real. For `terragrunt-infra`, the name is the Terragrunt stack to apply, so the `infra` component needs stacks named `dev` and `prd`.

If the repository only needs checks and never deploys, leave `deployments` out:

```yaml
project: my-project
```

The `deployments` block is all or nothing: when it is present, both `environments` and `sequence` are required. See [Deployments & environments](../concepts.md#deployments--environments).

## 3. Add the infrastructure component

This is the [`terragrunt-infra`](../configuring-components/terragrunt-infra.md) type. For a different kind of component, find its type in [Configuring components](../configuring-components/index.md#types-of-components) and follow its **Definition** and **Fields** sections instead.

Create `.components/infra/info.yml`:

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/slingshot-pipelines/jsonschemas/main/schemas/component/v1/component.schema.json

component: infra
type: terragrunt-infra
path: infra
```

Three fields are common to every component:

| Field | What it does |
|-------|--------------|
| `component` | The component's name. Use the same name as its directory in `.components`. |
| `type` | What the component is. This decides which fields are allowed and which check and deploy workflows apply |
| `path` | The directory of the repository that holds the component's files |

`path` also decides what counts as a change. A commit that touches a file under `infra/` marks `infra` as changed, and only changed components are checked on a pull request or deployed on merge. A file outside every component's `path` triggers nothing.

## 4. Add the lambda component

The [`lambda`](../configuring-components/lambda.md) type needs more than the common fields. Types differ like this, so always check the page for yours. Create `.components/api/info.yml`:

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/slingshot-pipelines/jsonschemas/main/schemas/component/v1/component.schema.json

component: api
type: lambda
path: api
source-language: go
subpaths:
  src: src
  build: build
  infra: infra
```

- `source-language` is `go` or `node`.
- `subpaths` says where things are inside the component's `path`: the source (`src`), the compiled output (`build`) and the Lambda's infrastructure (`infra`). All three are required.

Each component type accepts its own set of fields, and anything else is rejected. The [page for each type](../configuring-components/index.md#types-of-components) lists them, including the other types you may need, such as [`library`](../configuring-components/library.md), [`s3-website`](../configuring-components/s3-website.md) and [`github-action`](../configuring-components/github-action.md). The shared fields are in [Common fields](../configuring-components/index.md#common-fields).

Two optional fields are available on some types:

- `release: false` skips releasing a component. It is accepted by `lambda`, `library`, `s3-website`, `terraform-modules` and `terragrunt-infra`.
- `deployments` gives a component its own environments and sequence. It is accepted by `lambda`, `s3-website` and `terragrunt-infra`. Leave it out unless one component deploys differently from the rest of the project.

## 5. Validate the files

The `yaml-language-server` line at the top of each file points editors that support it, such as VS Code with the YAML extension, at the schema. You get autocompletion, and a field that is not in the schema, like a typo in `source-language`, is underlined as you type.

To check from the command line, use the same tool as the `check-components` workflow, the [jsonschema](https://github.com/sourcemeta/jsonschema) CLI. Install the two schemas once:

```bash
jsonschema install https://raw.githubusercontent.com/slingshot-pipelines/jsonschemas/main/schemas/project/v1/project.schema.json /tmp/project-schema/project.schema.json
jsonschema install https://raw.githubusercontent.com/slingshot-pipelines/jsonschemas/main/schemas/component/v1/component.schema.json /tmp/component-schema/component.schema.json
```

Then validate the project and each component:

```bash
jsonschema validate /tmp/project-schema/project.schema.json .components/info.yml
jsonschema validate /tmp/component-schema/component.schema.json .components/infra/info.yml
jsonschema validate /tmp/component-schema/component.schema.json .components/api/info.yml
```

You do not need to run these by hand in future: the pipeline you build in the next tutorial runs the same validation on every pull request.

## Common mistakes

| Symptom | Likely cause |
|---------|--------------|
| A component is never checked or deployed | Its `info.yml` is not at `.components/<name>/info.yml`, or its `path` is not the directory that changed |
| Validation fails on a field you added | The type does not accept that field. The schema rejects unknown fields |
| Validation fails on `deployments` | Either `environments` or `sequence` is missing. Both are required |
| A deploy to an environment fails to find its stack | The environment name has no matching stack in the component. The name must match exactly |

## Next steps

Commit the `.components` directory. Nothing happens yet, because no workflows use it. Continue with [Set up your pipeline](./set-up-your-pipeline.md).

For a full reference of the fields on each type, see [Configuring components](../configuring-components/index.md).
