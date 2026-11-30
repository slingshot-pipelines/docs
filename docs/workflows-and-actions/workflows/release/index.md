---
sidebar_position: 1
---

# Release

Release workflows tag and publish new versions of components, using semantic versioning. Run them after changes are merged to the default branch.

| Workflow | Component type | What it does |
|---|---|---|
| [`release-library / release-libraries`](./release-library.md) | [`library`](../../../configuring-components/library.md) | Tags and releases a library component using semantic versioning. |
| [`release-terraform-module`](./release-terraform-module.md) | [`terraform-module`](../../../configuring-components/terraform-module.md) | Tags and releases a single Terraform module component. |
| [`release-terraform-modules`](./release-terraform-modules.md) | [`terraform-modules`](../../../configuring-components/terraform-modules.md) | Tags and releases the changed Terraform modules of a component. |
| [`tag-and-release`](./tag-and-release.md) | n/a | Creates a semver git tag and a GitHub release. Called by the other release workflows. |
