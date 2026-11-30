---
sidebar_position: 3
---

# check-github-action / check-github-actions

Lints and tests a GitHub Action component. When `GENERATE_DOCS` is true (the default), it also regenerates the action's documentation and commits any changes.

`check-github-actions` is the plural form: it takes a JSON array in `COMPONENTS` and runs `check-github-action` for each.

Used for [`github-action`](../../../configuring-components/github-action.md) components.

## `check-github-action`

Definition: [`check-github-action.yml`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/check-github-action.yml). Reference it as:

```yaml
uses: slingshot-pipelines/workflows/.github/workflows/check-github-action.yml@check-github-action/v0
```

### Inputs

| Input | Type | Required | Default | Description |
|---|---|---|---|---|
| `COMPONENT` | string | true |  |  |
| `GENERATE_DOCS` | boolean | false | `true` |  |

### Secrets

| Secret | Required | Description |
|---|---|---|
| `WRITER_APP_CLIENT_ID` | false |  |
| `WRITER_APP_PRIVATE_KEY` | false |  |

### Outputs

None.

## `check-github-actions`

Definition: [`check-github-actions.yml`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/check-github-actions.yml). Reference it as:

```yaml
uses: slingshot-pipelines/workflows/.github/workflows/check-github-actions.yml@check-github-actions/v1
```

### Inputs

| Input | Type | Required | Default | Description |
|---|---|---|---|---|
| `COMPONENTS` | string | true |  | A JSON array of GitHub actions to check |
| `GENERATE_DOCS` | boolean | false | `true` |  |

### Secrets

| Secret | Required | Description |
|---|---|---|
| `WRITER_APP_CLIENT_ID` | false |  |
| `WRITER_APP_PRIVATE_KEY` | false |  |

### Outputs

None.
