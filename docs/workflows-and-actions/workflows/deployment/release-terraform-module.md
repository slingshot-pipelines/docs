---
sidebar_position: 8
---

# release-terraform-module

Tags and releases a single Terraform module component. When files under the component's `path` (default: the repository root) changed, it tags the module with a semver patch release plus floating major and minor tags, via [`tag-and-release`](./tag-and-release.md). The tag prefix comes from the component's optional `tag-prefix` field, which defaults to `v`.

Used for [`terraform-module`](../../../configuring-components/terraform-module.md) components.

Definition: [`release-terraform-module.yml`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/release-terraform-module.yml). Reference it as:

```yaml
uses: slingshot-pipelines/workflows/.github/workflows/release-terraform-module.yml@release-terraform-module/v0
```

## Inputs

| Input | Type | Required | Default | Description |
|---|---|---|---|---|
| `COMPONENT` | string | true |  |  |

## Secrets

| Secret | Required | Description |
|---|---|---|
| `WRITER_APP_CLIENT_ID` | false |  |
| `WRITER_APP_PRIVATE_KEY` | false |  |

## Outputs

None.
