# Terraform checksum validation

The `tf-plan`, `tf-apply`, `tf-feature`, `tf-destroy` and `tf-cleanup` workflows can check the Terraform binary against a SHA-256 pinned in this repository (`actions/terraform-install/checksums.txt`) before it runs. A binary that does not match fails the job, so a tampered release on `releases.hashicorp.com` never executes.

The check is off by default.

## Switch it on

Set the input on the workflow call:

```yaml
with:
  tf_verify_checksum: 'true'
```

or set the variable `tf_verify_checksum` to `true` at environment, repository or organization level. The input wins over the variable. A variable only takes effect where it resolves: an environment-level variable needs the job to use that environment. The input always applies.

A verified run shows a "Terraform verified" notice.

The root module (`tf_dir`) must declare an exact version, for example `required_version = "1.17.3"` or `"= 1.17.3"`. Ranges such as `~> 1.13` or `>= 1.7` fail. The version is read from the checked-out ref, so a ref deployed with `gh_checkout_ref` needs the exact pin too.

The check locks the dflook Terraform cache with `chattr +i`, which assumes GitHub-hosted Linux runners. The immutable files would block temp cleanup on a persistent self-hosted runner.

Where `chattr` is not available, set `tf_checksum_lock: 'false'` (input or variable) to skip the lock. The zip is still verified and used, but dflook is no longer prevented from downloading a different Terraform version.

## Version not in the table

Pass the SHA-256 of the Terraform zip as the `tf_checksum` input, or set the variable `tf_checksum`. It is used only when the version has no entry in `checksums.txt`; a listed version ignores it. Passing `tf_checksum` as an input also switches the check on.

Take the SHA from an independent source, not only HashiCorp's own release page. It must be the SHA of the `linux_amd64` zip, which is what GitHub-hosted runners use.

## Add a version

1. Take the two Linux lines (`linux_amd64` and `linux_arm64`) from `terraform_<version>_SHA256SUMS` on `releases.hashicorp.com`.
2. Confirm both hashes against an independent source, not only HashiCorp's own release page.
3. Add them to `actions/terraform-install/checksums.txt` and open a `fix:` PR.
