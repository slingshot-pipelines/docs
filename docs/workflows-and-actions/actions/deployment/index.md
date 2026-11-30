---
sidebar_position: 1
---

# Deployment

The actions a [deploy workflow](../../deploy-workflows.md) is built from.

| Action | Version | What it does |
|---|---|---|
| [`parse-dispatch-event`](./parse-dispatch-event.md) | `v0` | Reads the `client_payload` of a deploy `repository_dispatch` event, which carries `component`, `component-type`, `environment` and `tag`. |
| [`parse-sequence`](./parse-sequence.md) | `v0` | Works out where a component is in its [deployment sequence](../../../concepts.md#how-a-sequence-runs): whether it is finished, and which environment comes next. |
| [`dispatch-next`](./dispatch-next.md) | `v0` | Dispatches the deploy event for the next environment in the sequence, named `deploy-<component-type>-<environment>`. |
| [`promote-prerelease`](./promote-prerelease.md) | `v0` | Promotes a prerelease to a release. |
