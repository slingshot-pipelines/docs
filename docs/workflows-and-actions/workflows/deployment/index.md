---
sidebar_position: 1
---

# Deployment

Deployment workflows deploy components to environments. They run once per environment, from your own deploy workflow: see the [Quick start](../../../quick-start.md#deploy-a-component-type). Releasing new versions is covered by the [Release](../release/index.md) workflows, and shared building blocks such as `terragrunt-apply` are under [Other](../other/index.md).

| Workflow | Component type | What it does |
|---|---|---|
| [`deploy-sequence-start`](./deploy-sequence-start.md) | n/a | Starts the [deployment sequence](../../../concepts.md#how-a-sequence-runs) for a component that changed. |
| [`deploy-lambda`](./deploy-lambda.md) | [`lambda`](../../../configuring-components/lambda.md) | Builds and deploys a Lambda component end to end. |
| [`deploy-s3-website`](./deploy-s3-website.md) | [`s3-website`](../../../configuring-components/s3-website.md) | Builds and deploys a static website component to S3 and CloudFront, entirely through its infrastructure. |
| [`deploy-terragrunt-infra`](./deploy-terragrunt-infra.md) | [`terragrunt-infra`](../../../configuring-components/terragrunt-infra.md) | Applies a component's Terragrunt infrastructure changes for an environment. |
