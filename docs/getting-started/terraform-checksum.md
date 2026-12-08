# Terraform checksum validation

The `tf-plan`, `tf-apply`, `tf-feature`, `tf-destroy` and `tf-cleanup` workflows check the Terraform binary against a SHA-256 pinned in this repository (`actions/terraform-install/checksums.txt`) before it runs. A binary that does not match fails the job, so a tampered release on `releases.hashicorp.com` never executes.

The check needs an exact version in the root module (`tf_dir`), for example `required_version = "1.17.3"` or `"= 1.17.3"`. Ranges such as `~> 1.13` or `>= 1.7` fail, and so does a version that is not in the table.

## Switch it off

Set the input on the workflow call:

```yaml
with:
  tf_verify_checksum: 'false'
```

or the repository or environment variable `tf_verify_checksum` to `false`. The input wins over the variable. The workflows then install Terraform as before and print a warning.

## Add a version

1. Take the two Linux lines (`linux_amd64` and `linux_arm64`) from `terraform_<version>_SHA256SUMS` on `releases.hashicorp.com`.
2. Confirm both hashes against an independent source, not only HashiCorp's own release page.
3. Add them to `actions/terraform-install/checksums.txt` and open a `fix:` PR.
