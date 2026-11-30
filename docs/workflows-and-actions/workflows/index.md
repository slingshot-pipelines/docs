---
sidebar_position: 1
---

# Workflows

All reusable workflows live in [`slingshot-pipelines/workflows`](https://github.com/slingshot-pipelines/workflows) and are referenced as `slingshot-pipelines/workflows/.github/workflows/<name>.yml@<name>/<version>`. They are split into these groups:

- [Checks](./checks/index.md) run on pull requests, for the components that changed.
- [Deployment](./deployment/index.md) covers deploying components to environments.
- [Release](./release/index.md) covers tagging and publishing new versions of components.
- [Other](./other/index.md) covers building blocks that other workflows call, and manual maintenance tasks.

Each workflow has its own page with its inputs, secrets and outputs. The same tables are in the repository's `docs/<name>/README.md`.
