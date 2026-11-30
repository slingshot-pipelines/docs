---
sidebar_position: 6
---

# check-library / check-libraries

Runs CI checks for a library component: lints the source and runs unit tests. It resolves the component's path and language from its `.components` metadata, sets up the matching toolchain, and fails if linting produces uncommitted changes.

`check-libraries` is the plural form: it takes a JSON array in `COMPONENTS` and runs `check-library` for each.

Used for [`library`](../../../configuring-components/library.md) components.

## `check-library`

Definition: [`check-library.yml`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/check-library.yml). Reference it as:

```yaml
uses: slingshot-pipelines/workflows/.github/workflows/check-library.yml@check-library/v0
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

## `check-libraries`

Definition: [`check-libraries.yml`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/check-libraries.yml). Reference it as:

```yaml
uses: slingshot-pipelines/workflows/.github/workflows/check-libraries.yml@check-libraries/v0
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
