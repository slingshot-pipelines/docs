---
sidebar_position: 10
---

# tag-and-release

Creates a semver git tag and a GitHub release. Given a tag prefix, it computes the next patch version, pushes the tag and creates the release. When `FLOATING_TAGS` is enabled it also updates the major and minor floating tags, so consumers can pin to a version range.

This is a building block: the release workflows call it internally.

Definition: [`tag-and-release.yml`](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/tag-and-release.yml). Reference it as:

```yaml
uses: slingshot-pipelines/workflows/.github/workflows/tag-and-release.yml@tag-and-release/v0
```

## Inputs

| Input | Type | Required | Default | Description |
|---|---|---|---|---|
| `FLOATING_TAGS` | boolean | false | `false` |  |
| `JOB_NAME` | string | true |  |  |
| `RELEASE` | boolean | false | `true` | Publish a GitHub release for the tag. If false, the tag is still created and pushed |
| `TAG_PREFIX` | string | true |  |  |

## Secrets

| Secret | Required | Description |
|---|---|---|
| `APP_CLIENT_ID` | false |  |
| `APP_PRIVATE_KEY` | false |  |

## Outputs

None.
