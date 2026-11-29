---
sidebar_position: 7
---

# terraform-module

A single reusable Terraform module. To release several modules from one directory, use [`terraform-modules`](./terraform-modules.md) instead.

## Definition

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/slingshot-pipelines/jsonschemas/main/schemas/component/v1/component.schema.json

component: my-module
type: terraform-module
path: modules/my-module
tag-prefix: v
```

## Fields

| Field | Required | Description |
|-------|----------|-------------|
| `component` | yes | Name of the component |
| `type` | yes | `terraform-module` |
| `path` | no | Directory of the module itself, containing its `.tf` files. Defaults to `.`, the repository root |
| `tag-prefix` | no | Prefix for semver tags. Defaults to `v`, so version `0.0.0` is tagged `v0.0.0` |

No other fields are allowed. The schema is [`terraform-module.schema.json`](https://github.com/slingshot-pipelines/jsonschemas/blob/main/schemas/component-types/v1/terraform-module.schema.json).

## Workflows

| Stage | Workflow | Inputs |
|-------|----------|--------|
| Check | [`check-terraform-module`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/check-terraform-module.yml) | `COMPONENT`, `TERRAFORM_VERSION` (optional), `TERRAGRUNT_VERSION` (optional) |
| Release | [`release-terraform-module`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/release-terraform-module.yml) | `COMPONENT` |

When files under `path` change (any file in the repository, if `path` is omitted), the release workflow tags the module with the next patch version, plus floating major and minor tags (for example `v1` and `v1.2`). There are no plural versions of these workflows, because a component holds one module.

Workflow inputs and secrets are documented in the [workflows repository](https://github.com/slingshot-pipelines/workflows).
