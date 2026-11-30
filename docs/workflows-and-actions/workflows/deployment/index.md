---
sidebar_position: 1
---

# Deployment

Deployment workflows deploy components to environments and release them. The deploy workflows run once per environment, from your own deploy workflow: see [Writing a deploy workflow](../../deploy-workflows.md). The release workflows tag and publish new versions. A few are building blocks that the others call.

| Workflow | Component type | What it does |
|---|---|---|
| [`deploy-sequence-start`](./deploy-sequence-start.md) | n/a | Starts the [deployment sequence](../../../concepts.md#how-a-sequence-runs) for a component that changed. |
| [`deploy-lambda`](./deploy-lambda.md) | [`lambda`](../../../configuring-components/lambda.md) | Builds and deploys a Lambda component end to end. |
| [`deploy-s3-website`](./deploy-s3-website.md) | [`s3-website`](../../../configuring-components/s3-website.md) | Builds and deploys a static website component to S3 and CloudFront, entirely through its infrastructure. |
| [`deploy-terragrunt-infra`](./deploy-terragrunt-infra.md) | [`terragrunt-infra`](../../../configuring-components/terragrunt-infra.md) | Applies a component's Terragrunt infrastructure changes for an environment. |
| [`terragrunt-apply`](./terragrunt-apply.md) | n/a | Applies Terragrunt infrastructure changes for a set of stacks in parallel. |
| [`terragrunt-unlock`](./terragrunt-unlock.md) | n/a | Manually removes a stuck Terragrunt state lock for a stack and unit. |
| [`release-library`](./release-library.md) / `release-libraries` | [`library`](../../../configuring-components/library.md) | Tags and releases a library component using semantic versioning. |
| [`release-terraform-module`](./release-terraform-module.md) | [`terraform-module`](../../../configuring-components/terraform-module.md) | Tags and releases a single Terraform module component. |
| [`release-terraform-modules`](./release-terraform-modules.md) | [`terraform-modules`](../../../configuring-components/terraform-modules.md) | Tags and releases the changed Terraform modules of a component. |
| [`tag-and-release`](./tag-and-release.md) | n/a | Creates a semver git tag and a GitHub release. |
