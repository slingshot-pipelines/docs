---
sidebar_position: 1
---

# check-components

Validates the `.components` manifest. It checks that the root `.components/info.yml` defines a project name and that every component's `info.yml` includes the required `component`, `type` and `path` keys. Run it first, so misconfigured metadata is caught before other workflows try to resolve component paths.

Takes no inputs.

Definition: [`check-components.yml`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/check-components.yml). Reference it as:

```yaml
uses: slingshot-pipelines/workflows/.github/workflows/check-components.yml@check-components/v0
```

## Inputs

None.

## Secrets

None.

## Outputs

None.
