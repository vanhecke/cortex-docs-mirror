# Azure GitHub Actions OIDC trust policy is insecurely configured misconfiguration detected in code
RuleID: APPSEC_AZURE_249
Sev: HIGH
Cat: IAM
FW: Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-azure-249

## Impact

This rule detects whether Azure GitHub Actions OIDC trust policies are insecurely configured, potentially allowing security vulnerabilities. Misconfigured policies can allow unauthorized access or introduce potential exploits via wildcards, abusable claims, or improperly formatted repository claims.

## How to Fix

To mitigate this issue, ensure that the subject claims are securely specified (such as using specific repository or organization identifiers), without using wildcards in critical positions (such as the organization or repository name), and conform to standardized formats. See the documentation for more details. Terraform Resource: azuread_application_federated_identity_credential, azuread_application Argument: identity_federation, subject To mitigate this issue, ensure your azuread_application_federated_identity_credential or azuread_application resources do not use insecure subject claims. Avoid wildcards (*) or unsafe claim structures. Ensure claims follow safe and restricted formats. Abusable claims include: "workflow", "environment", "ref", "context", "head_ref", "base_ref" Use a specific repository reference. Example: resource "azuread_application_federated_identity_credential" "example" { ... subject = "*" subject = "repo:organization/repository" }
