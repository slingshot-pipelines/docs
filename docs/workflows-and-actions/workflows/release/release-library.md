---
sidebar_position: 2
---

# release-library / release-libraries

Tags and releases a library component using semantic versioning. It reads the component's `tag-prefix` from its metadata, computes the next patch version from the existing git tags, creates and pushes the tag and publishes a GitHub release. Run it after changes are merged to the default branch.

`release-libraries` is the plural form: it takes a JSON array in `COMPONENTS` and runs `release-library` for each.

Used for [`library`](../../../configuring-components/library.md) components.

## `release-library`

Definition: [`release-library.yml`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/release-library.yml). Reference it as:

```yaml
uses: slingshot-pipelines/workflows/.github/workflows/release-library.yml@release-library/v1
```

### Inputs

| Input | Type | Required | Default | Description |
|---|---|---|---|---|
| `COMPONENT` | string | true |  |  |

### Secrets

| Secret | Required | Description |
|---|---|---|
| `WRITER_APP_CLIENT_ID` | false |  |
| `WRITER_APP_PRIVATE_KEY` | false |  |

### Outputs

None.

## `release-libraries`

Definition: [`release-libraries.yml`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/release-libraries.yml). Reference it as:

```yaml
uses: slingshot-pipelines/workflows/.github/workflows/release-libraries.yml@release-libraries/v0
```

### Inputs

| Input | Type | Required | Default | Description |
|---|---|---|---|---|
| `COMPONENTS` | string | true |  |  |

### Secrets

| Secret | Required | Description |
|---|---|---|
| `WRITER_APP_CLIENT_ID` | false |  |
| `WRITER_APP_PRIVATE_KEY` | false |  |

### Outputs

None.
