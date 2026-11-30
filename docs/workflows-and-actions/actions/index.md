---
sidebar_position: 1
---

# Actions

Actions are small steps you use inside a job with `uses:`. Each lives in its own repository named `slingshot-pipelines/action-<name>` (an action repository can hold several actions, one per directory) and is versioned with a major-version tag such as `@v0`. They are split into three groups:

- [Pipeline](./pipeline/index.md): detect changed components and gate pull requests.
- [Deployment](./deployment/index.md): the pieces of a deploy workflow.
- [Terraform & Terragrunt](./terraform-terragrunt/index.md): install, lint, plan and apply infrastructure.

Each action has its own page with its inputs and outputs. For how these fit into a pipeline, see [Workflows & actions](../index.md).
