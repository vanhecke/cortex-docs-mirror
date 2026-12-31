# GCP GitHub Actions OIDC trust policy is insecurely configured misconfiguration detected in code
RuleID: APPSEC_GCP_125
Sev: HIGH
Cat: IAM
FW: Terraform, Terraform Plan
Prov: GCP
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-gcp-125

## Impact

This rule detects whether GCP GitHub Actions OIDC trust policies are insecurely configured, potentially allowing security vulnerabilities. Misconfigured policies can allow unauthorized access or introduce potential exploits via wildcards, abusable claims, or improperly formatted repository claims.

## How to Fix

Resource: google_iam_workload_identity_pool_provider Arguments: role To mitigate this issue, make sure your google_iam_workload_identity_pool_provider resource is properly configured without insecure claims. Avoid wildcards (*) or unsafe claim structures. Ensure claims follow safe and restricted formats. Abusable claims include: "workflow", "environment", "ref", "context", "head_ref", "base_ref" Use a specific repository reference. Example: resource "google_iam_workload_identity_pool_provider" "example" { ... issuer_uri = "https://token.actions.githubusercontent.com" attribute_mapping = { "google.subject" = "assertion.sub" } - attribute_condition = "assertion.sub == 'repo:*'" + attribute_condition = "assertion.sub == 'repo:organization/repository'" }
