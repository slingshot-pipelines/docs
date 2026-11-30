---
sidebar_position: 4
---

# check-json-schemas

Lints and formats a collection of JSON Schemas with [`jsonschema`](https://github.com/sourcemeta/jsonschema), committing any formatting changes it makes.

This workflow is **plural only**: it takes a JSON array in `COMPONENTS` and checks each component in a matrix.

Used for [`json-schemas`](../../../configuring-components/json-schemas.md) components.

Definition: [`check-json-schemas.yml`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/check-json-schemas.yml). Reference it as:

```yaml
uses: slingshot-pipelines/workflows/.github/workflows/check-json-schemas.yml@check-json-schemas/v1
```

## Inputs

| Input | Type | Required | Default | Description |
|---|---|---|---|---|
| `COMPONENTS` | string | true |  |  |

## Secrets

| Secret | Required | Description |
|---|---|---|
| `WRITER_APP_CLIENT_ID` | false |  |
| `WRITER_APP_PRIVATE_KEY` | false |  |

## Outputs

None.
