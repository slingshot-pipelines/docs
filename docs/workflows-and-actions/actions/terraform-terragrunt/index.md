---
sidebar_position: 1
---

# Terraform & Terragrunt

Actions used by the infrastructure workflows. They are also usable in your own workflows.

| Action | Version | What it does |
|---|---|---|
| [`terragrunt/install`](./terragrunt-install.md) | `v0` | Installs Terraform and Terragrunt, and records the installed versions in the environment (`TG_INSTALL_TG_VERSION` and `TG_INSTALL_TF_PATH`) so later steps, such as [`terragrunt/exec`](./terragrunt-exec.md), use the same ones. |
| [`terragrunt/exec`](./terragrunt-exec.md) | `v0` | Runs a Terragrunt command, using the versions recorded by [`terragrunt/install`](./terragrunt-install.md). |
| [`terragrunt/lint`](./terragrunt-lint.md) | `v0` | Formats and validates Terragrunt code. |
| [`terragrunt/matrix`](./terragrunt-matrix.md) | `v0` | Builds the list of Terragrunt stacks to plan or apply. |
| [`terragrunt/stack-info`](./terragrunt-stack-info.md) | `v0` | Reads a stack's `stack.yml` info file and outputs the values needed to deploy it: the AWS account, the worker role to assume and the state bucket. |
| [`terraform/lint`](./terraform-lint.md) | `v0` | Formats and documents Terraform modules. |
