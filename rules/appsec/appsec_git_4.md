# GitHub Actions Environment Secrets defined in Terraform are not encrypted misconfiguration detected
RuleID: APPSEC_GIT_4
Sev: HIGH
Cat: Storage
Subcat: Encryption
FW: Terraform
Prov: OTHER
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-git-4

## Impact

In the GitHub Terraform provider, there is an optional field to include a plaintext string of the secret. If this is checked into code, it will expose the secret.

## How to Fix

Resource: github_actions_environment_secret, github_actions_organization_secret, github_actions_secret Attribute: plaintext_value resource "github_actions_environment_secret" "test_secret" { ... - plaintext_value = "example%value" }
