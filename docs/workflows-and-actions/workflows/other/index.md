---
sidebar_position: 1
---

# Other

Workflows that are neither checks, deployments nor releases: building blocks that other workflows call, and manual maintenance tasks.

| Workflow | Component type | What it does |
|---|---|---|
| [`terragrunt-apply`](./terragrunt-apply.md) | n/a | Applies Terragrunt infrastructure changes for a set of stacks in parallel. Called by [`deploy-terragrunt-infra`](../deployment/deploy-terragrunt-infra.md). |
| [`terragrunt-unlock`](./terragrunt-unlock.md) | n/a | Manually removes a stuck Terragrunt state lock for a stack and unit. |
