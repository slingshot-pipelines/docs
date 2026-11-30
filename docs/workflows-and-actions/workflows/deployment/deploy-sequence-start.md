---
sidebar_position: 1
---

# deploy-sequence-start

Starts the [deployment sequence](../../../concepts.md#how-a-sequence-runs) for a component that changed. It parses the component's sequence, tags the next patch version (`<component>/v<version>`) and creates a GitHub release, which is a prerelease until the last environment in the sequence. Unless the sequence is already complete, it then dispatches the deploy event for the next environment.

Set `release: false` on the component to tag without publishing a release. The optional `WRITER_APP_CLIENT_ID` and `WRITER_APP_PRIVATE_KEY` secrets are used to create an app token for tagging and dispatching, falling back to the default token.

The per-environment deploy workflow that receives the event is your own: see the [Quick start](../../../quick-start.md#deploy-a-component-type) for a complete example.

Definition: [`deploy-sequence-start.yml`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/deploy-sequence-start.yml). Reference it as:

```yaml
uses: slingshot-pipelines/workflows/.github/workflows/deploy-sequence-start.yml@deploy-sequence-start/v0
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
