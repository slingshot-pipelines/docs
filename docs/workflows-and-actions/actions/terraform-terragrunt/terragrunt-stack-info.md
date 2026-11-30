---
sidebar_position: 5
---

# terragrunt/stack-info

Reads a stack's `stack.yml` info file and outputs the values needed to deploy it: the AWS account, the worker role to assume and the state bucket.

Reference it as:

```yaml
uses: slingshot-pipelines/action-terragrunt/stack-info@v0
```

## Example

```yaml
- id: stack
  uses: slingshot-pipelines/action-terragrunt/stack-info@v0
  with:
    INFO_FILE: infra/stacks/dev/stack.yml
```

## Inputs

| Input | Required | Description |
|---|---|---|
| `INFO_FILE` | yes | Stack info file to parse |

## Outputs

| Output | Description |
|---|---|
| `aws-account-id` | AWS account ID |
| `assume-role-arn` | Worker role to assume |
| `states-bucket` | S3 bucket for Terraform remote state |
