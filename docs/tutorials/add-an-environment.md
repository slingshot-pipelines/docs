---
sidebar_position: 4
---

# Add an environment

This tutorial adds a `stg` environment between `dev` and `prd` for a `terragrunt-infra` component. It starts from the project in the [Quick start](../quick-start.md). For the ideas behind it, see [Deployments & environments](../concepts.md#deployments--environments).

## 1. Declare it and put it in the sequence

In `.components/info.yml`, add `stg` under `environments` and between `dev` and `prd` in `sequence`:

```yaml
project: my-project

deployments:
  environments:
    dev: {}
    stg: {}
    prd: {}

  sequence:
    - environment: dev
    - environment: stg
    - environment: prd
```

## 2. Add its event to the deploy workflow

Each environment has its own `repository_dispatch` event. Without one, the sequence stops before `stg`. In `.github/workflows/deploy-terragrunt-infra.yml`:

```yaml
on:
  repository_dispatch:
    types:
      - deploy-terragrunt-infra-dev
      - deploy-terragrunt-infra-stg
      - deploy-terragrunt-infra-prd
```

Do the same in the deploy workflow of every other component type that deploys to the project's environments.

## 3. Add the component's configuration for `stg`

What this means depends on the component type, because the environment is only a name that the type maps to something real. For `terragrunt-infra`, the environment is passed to Terragrunt as the stack to apply, so add a stack named `stg` alongside the existing ones.

## 4. Open a pull request

The pull request checks run for the components that changed. After merging, the next change to a component starts a sequence that deploys to `dev`, then `stg`, then `prd`, and promotes the prerelease once `prd` succeeds.

To deploy to `stg` straight away, without waiting for a change, run the deploy workflow manually with the `COMPONENT`, `ENVIRONMENT` (`stg`) and `TAG` of a release. Leave `DISPATCH_NEXT` off to stop after `stg`. See [Manual deploys](../concepts.md#manual-deploys).
