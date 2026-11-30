---
sidebar_position: 9
---

# release-terraform-modules

Tags and releases the changed Terraform modules of a component. It detects which modules were modified (or all of them when `ALL` is set), then tags each with a semver patch release and optional floating major and minor tags, via [`tag-and-release`](./tag-and-release.md).

Used for [`terraform-modules`](../../../configuring-components/terraform-modules.md) components.

Definition: [`release-terraform-modules.yml`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/release-terraform-modules.yml). Reference it as:

```yaml
uses: slingshot-pipelines/workflows/.github/workflows/release-terraform-modules.yml@release-terraform-modules/v0
```

## Inputs

| Input | Type | Required | Default | Description |
|---|---|---|---|---|
| `ALL` | boolean | false | `false` |  |
| `COMPONENT` | string | true |  |  |

## Secrets

| Secret | Required | Description |
|---|---|---|
| `WRITER_APP_CLIENT_ID` | false |  |
| `WRITER_APP_PRIVATE_KEY` | false |  |

## Outputs

None.
