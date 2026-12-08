---
title: Terraform Plan
---

<!-- action-docs-header source=".github/workflows/tf-plan.yaml" -->
## Terraform Plan
<!-- action-docs-header source=".github/workflows/tf-plan.yaml" -->

## Description

This workflow runs `terraform plan` and uploads the plan to Github Action summary and creates a PR comment.

<!-- action-docs-inputs source=".github/workflows/tf-plan.yaml" -->
### Inputs

| name | description | type | required | default |
| --- | --- | --- | --- | --- |
| `environment` | <p>Environment to deploy.</p> | `string` | `false` | `""` |
| `gh_deployment` | <p>Whether to create a GitHub deployment object when an environment is used.</p> | `boolean` | `false` | `true` |
| `aws_account_id` | <p>The AWS account ID.</p> | `string` | `false` | `""` |
| `aws_region` | <p>The AWS region.</p> | `string` | `false` | `""` |
| `aws_role_name` | <p>The name of the role to assume with OIDC.</p> | `string` | `false` | `""` |
| `aws_oidc_role_arn` | <p>AWS OIDC IAM role to assume</p> | `string` | `false` | `""` |
| `gh_artifact_path` | <p>Path to download artifacts to. If unset, default action workspace is used. If both 'gh<em>artifact</em>path' and 'gh<em>artifact</em>name' are unset, artifacts are not downloaded.</p> | `string` | `false` | `""` |
| `gh_artifact_name` | <p>Name of the artifact to download. If only 'gh<em>artifact</em>path' is set, then all artifacts are downloaded. If both 'gh<em>artifact</em>path' and 'gh<em>artifact</em>name' are unset, artifacts are not downloaded.</p> | `string` | `false` | `""` |
| `gh_checkout_ref` | <p>The branch, tag or SHA to checkout.</p> | `string` | `false` | `""` |
| `gh_artifact_pattern` | <p>A glob pattern to the artifacts that should be downloaded. Ignored if name is specified.</p> | `string` | `false` | `""` |
| `gh_artifact_merge_multiple` | <p>When multiple artifacts are matched, this changes the behavior of the destination directories. If true, the downloaded artifacts will be in the same directory specified by path. If false, the downloaded artifacts will be extracted into individual named directories within the specified path. Optional. Default is 'false'.</p> | `boolean` | `false` | `""` |
| `gh_comment` | <p>Whether to post a comment on the PR with the Terraform plan</p> | `string` | `false` | `changes-only` |
| `tf_dir` | <p>Path to the Terraform root module to apply.</p> | `string` | `false` | `""` |
| `tf_backend_configs` | <p>List of Terraform backend config values, one per line.</p> | `string` | `false` | `""` |
| `tf_backend_config_files` | <p>List of Terraform backend config files to use, one per line. Paths should be relative to the GitHub Actions workspace.</p> | `string` | `false` | `""` |
| `tf_var_files` | <p>List of tfvars files to use, one per line. Paths should be relative to the GitHub Actions workspace.</p> | `string` | `false` | `""` |
| `tf_vars` | <p>Variables to set for the Terraform plan. This should be valid Terraform syntax.</p> | `string` | `false` | `""` |
| `tf_pre_run` | <p>Command to run before Terraform is executed.</p> | `string` | `false` | `""` |
| `ecr_public_login` | <p>Log in to ECR Public before Terraform runs so Helm chart pulls from public.ecr.aws are authenticated. The AWS role needs ecr-public:GetAuthorizationToken and sts:GetServiceBearerToken.</p> | `boolean` | `false` | `false` |
| `tf_workspace` | <p>Terraform workspace</p> | `string` | `false` | `""` |
| `gh_token_broker_url` | <p>Token broker exchange URL, such as https://github-sts.example.com/sts/exchange.</p> | `string` | `false` | `""` |
| `gh_token_broker_identity` | <p>Trust policy name at the token broker (the scope repository holds it as .github/chainguard/IDENTITY.sts.yaml). When set, Terraform gets the broker's GitHub App token as GITHUB_TOKEN, for the integrations/github provider; PR comments keep using the workflow token.</p> | `string` | `false` | `""` |
| `gh_token_broker_scope` | <p>Repository (owner/repo) the broker token is issued for. Defaults to the current repository.</p> | `string` | `false` | `""` |
| `tf_version` | <p>Terraform version to install for the format and validate steps. Defaults to the version the configuration asks for in required<em>version. With checksum validation on it must equal required</em>version.</p> | `string` | `false` | `""` |
| `tf_verify_checksum` | <p>Set to 'true' to check the Terraform binary against the SHA-256 pinned in this repository before it runs. Needs an exact required_version. Off by default.</p> | `string` | `false` | `""` |
| `tf_checksum` | <p>SHA-256 of the Terraform Linux zip for the pinned required_version. Used only when that version is not in this repository's checksum table. Passing it as an input also switches the check on.</p> | `string` | `false` | `""` |
| `tf_checksum_lock` | <p>Set to 'false' to skip locking the dflook Terraform cache with chattr after the checksum check. Use it only where chattr is not available.</p> | `string` | `false` | `""` |
<!-- action-docs-inputs source=".github/workflows/tf-plan.yaml" -->

<!-- action-docs-outputs source=".github/workflows/tf-plan.yaml" -->

<!-- action-docs-outputs source=".github/workflows/tf-plan.yaml" -->

<!-- action-docs-usage source=".github/workflows/tf-plan.yaml" project="dnd-it/github-workflows/.github/workflows/tf-plan.yaml" version="v2" -->
### Usage

```yaml
jobs:
  job1:
    uses: dnd-it/github-workflows/.github/workflows/tf-plan.yaml@v2
    with:
      environment:
      # Environment to deploy.
      #
      # Type: string
      # Required: false
      # Default: ""

      gh_deployment:
      # Whether to create a GitHub deployment object when an environment is used.
      #
      # Type: boolean
      # Required: false
      # Default: true

      aws_account_id:
      # The AWS account ID.
      #
      # Type: string
      # Required: false
      # Default: ""

      aws_region:
      # The AWS region.
      #
      # Type: string
      # Required: false
      # Default: ""

      aws_role_name:
      # The name of the role to assume with OIDC.
      #
      # Type: string
      # Required: false
      # Default: ""

      aws_oidc_role_arn:
      # AWS OIDC IAM role to assume
      #
      # Type: string
      # Required: false
      # Default: ""

      gh_artifact_path:
      # Path to download artifacts to. If unset, default action workspace is used. If both 'gh_artifact_path' and 'gh_artifact_name' are unset, artifacts are not downloaded.
      #
      # Type: string
      # Required: false
      # Default: ""

      gh_artifact_name:
      # Name of the artifact to download. If only 'gh_artifact_path' is set, then all artifacts are downloaded. If both 'gh_artifact_path' and 'gh_artifact_name' are unset, artifacts are not downloaded.
      #
      # Type: string
      # Required: false
      # Default: ""

      gh_checkout_ref:
      # The branch, tag or SHA to checkout.
      #
      # Type: string
      # Required: false
      # Default: ""

      gh_artifact_pattern:
      # A glob pattern to the artifacts that should be downloaded. Ignored if name is specified.
      #
      # Type: string
      # Required: false
      # Default: ""

      gh_artifact_merge_multiple:
      # When multiple artifacts are matched, this changes the behavior of the destination directories. If true, the downloaded artifacts will be in the same directory specified by path. If false, the downloaded artifacts will be extracted into individual named directories within the specified path. Optional. Default is 'false'.
      #
      # Type: boolean
      # Required: false
      # Default: ""

      gh_comment:
      # Whether to post a comment on the PR with the Terraform plan
      #
      # Type: string
      # Required: false
      # Default: changes-only

      tf_dir:
      # Path to the Terraform root module to apply.
      #
      # Type: string
      # Required: false
      # Default: ""

      tf_backend_configs:
      # List of Terraform backend config values, one per line.
      #
      # Type: string
      # Required: false
      # Default: ""

      tf_backend_config_files:
      # List of Terraform backend config files to use, one per line. Paths should be relative to the GitHub Actions workspace.
      #
      # Type: string
      # Required: false
      # Default: ""

      tf_var_files:
      # List of tfvars files to use, one per line. Paths should be relative to the GitHub Actions workspace.
      #
      # Type: string
      # Required: false
      # Default: ""

      tf_vars:
      # Variables to set for the Terraform plan. This should be valid Terraform syntax.
      #
      # Type: string
      # Required: false
      # Default: ""

      tf_pre_run:
      # Command to run before Terraform is executed.
      #
      # Type: string
      # Required: false
      # Default: ""

      ecr_public_login:
      # Log in to ECR Public before Terraform runs so Helm chart pulls from public.ecr.aws are authenticated. The AWS role needs ecr-public:GetAuthorizationToken and sts:GetServiceBearerToken.
      #
      # Type: boolean
      # Required: false
      # Default: false

      tf_workspace:
      # Terraform workspace
      #
      # Type: string
      # Required: false
      # Default: ""

      gh_token_broker_url:
      # Token broker exchange URL, such as https://github-sts.example.com/sts/exchange.
      #
      # Type: string
      # Required: false
      # Default: ""

      gh_token_broker_identity:
      # Trust policy name at the token broker (the scope repository holds it as .github/chainguard/IDENTITY.sts.yaml). When set, Terraform gets the broker's GitHub App token as GITHUB_TOKEN, for the integrations/github provider; PR comments keep using the workflow token.
      #
      # Type: string
      # Required: false
      # Default: ""

      gh_token_broker_scope:
      # Repository (owner/repo) the broker token is issued for. Defaults to the current repository.
      #
      # Type: string
      # Required: false
      # Default: ""

      tf_version:
      # Terraform version to install for the format and validate steps. Defaults to the version the configuration asks for in required_version. With checksum validation on it must equal required_version.
      #
      # Type: string
      # Required: false
      # Default: ""

      tf_verify_checksum:
      # Set to 'true' to check the Terraform binary against the SHA-256 pinned in this repository before it runs. Needs an exact required_version. Off by default.
      #
      # Type: string
      # Required: false
      # Default: ""

      tf_checksum:
      # SHA-256 of the Terraform Linux zip for the pinned required_version. Used only when that version is not in this repository's checksum table. Passing it as an input also switches the check on.
      #
      # Type: string
      # Required: false
      # Default: ""

      tf_checksum_lock:
      # Set to 'false' to skip locking the dflook Terraform cache with chattr after the checksum check. Use it only where chattr is not available.
      #
      # Type: string
      # Required: false
      # Default: ""
```
<!-- action-docs-usage source=".github/workflows/tf-plan.yaml" project="dnd-it/github-workflows/.github/workflows/tf-plan.yaml" version="v2" -->

# Example

# FAQ

**Q: Terraform fails with `429 Too Many Requests` or `toomanyrequests: Data limit exceeded` when the Helm provider pulls a chart from `oci://public.ecr.aws`. How do I fix it?**

A: Set `ecr_public_login: true`. ECR Public limits how much data anonymous clients can pull from one IP address. Runners share their IP addresses, so other jobs can use up that limit. With this input, the workflow logs in to ECR Public before Terraform runs, and chart pulls use your own, higher limit. The AWS role needs `ecr-public:GetAuthorizationToken` and `sts:GetServiceBearerToken`. The token always comes from `us-east-1`, so you don't need to change `aws_region`. The login works with or without `tf_pre_run`.

```yaml
    with:
      ecr_public_login: true
```
