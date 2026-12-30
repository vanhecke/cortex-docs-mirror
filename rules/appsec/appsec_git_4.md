# GitHub Actions Environment Secrets defined in Terraform are not encrypted misconfiguration detected

ID: appsec/appsec_git_4
Severity: High
Tags: cortex-cloud, appsec

In the GitHub Terraform provider, there is an optional field to include a plaintext string of the secret. If this is checked into code, it will expose the secret.

## Response

Resource: github_actions_environment_secret, github_actions_organization_secret, github_actions_secret Attribute: plaintext_value resource "github_actions_environment_secret" "test_secret" { ... - plaintext_value = "example%value" }
