---
sidebar_position: 1
---

# parse-dispatch-event

Reads the `client_payload` of a deploy `repository_dispatch` event, which carries `component`, `component-type`, `environment` and `tag`. It is the second step of a [deploy workflow](../../deploy-workflows.md#2-read-the-payload).

Reference it as:

```yaml
uses: slingshot-pipelines/action-deployment-sequence/parse-dispatch-event@v0
```

## Example

```yaml
- id: parse-dispatch-event
  uses: slingshot-pipelines/action-deployment-sequence/parse-dispatch-event@v0
  with:
    CLIENT_PAYLOAD: ${{ toJSON(github.event.client_payload) }}
```

## Inputs

| Input | Required | Description |
|---|---|---|
| `CLIENT_PAYLOAD` | yes | The event's `client_payload` |

## Outputs

| Output | Description |
|---|---|
| `COMPONENT` |  |
| `COMPONENT_TYPE` |  |
| `ENVIRONMENT` |  |
| `TAG` |  |
