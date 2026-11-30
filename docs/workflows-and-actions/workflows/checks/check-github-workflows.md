---
sidebar_position: 2
---

# check-github-workflows

Runs [actionlint](https://github.com/rhysd/actionlint) against the repository's own GitHub workflow files, to catch syntax errors, invalid expressions and other common CI configuration mistakes before they are merged.

Takes no inputs.

Definition: [`check-github-workflows.yml`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/check-github-workflows.yml). Reference it as:

```yaml
uses: slingshot-pipelines/workflows/.github/workflows/check-github-workflows.yml@check-github-workflows/v1
```

## Inputs

None.

## Secrets

| Secret | Required | Description |
|---|---|---|
| `WRITER_APP_CLIENT_ID` | false |  |
| `WRITER_APP_PRIVATE_KEY` | false |  |

## Outputs

None.
