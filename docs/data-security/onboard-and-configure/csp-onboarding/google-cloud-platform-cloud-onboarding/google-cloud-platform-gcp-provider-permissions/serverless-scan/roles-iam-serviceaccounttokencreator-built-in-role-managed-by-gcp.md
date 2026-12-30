# roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)

Path: Cortex Data Security Documentation > Onboard and configure > Cloud service provider (CSP) onboarding > Google Cloud Platform cloud onboarding > Google Cloud Platform (GCP) provider permissions > Serverless Scan permissions > roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/serverless-scan/roles-iam-serviceaccounttokencreator-built-in-role-managed-by-gcp
Products: cortex-data-security
Summary: Review the Google Cloud Platform (GCP) permissions that Cortex Data Security requests for the roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP) in the Serverless Scan capability.
(Built-in role, managed by GCP)

**Binding scope:** The single `outpost_scanner_service_account` (named `ctsc-<resource_suffix>` in the host project). The binding is created as a Terraform `google_service_account_iam_member` resource and is **not** propagated to the organization, folder, or project.

**Grantee:** The Cortex Data Security serverless scanner service account.

**Purpose:** Allows the Cortex Data Security serverless scanner to create short-lived OAuth tokens for the outpost scanner service account, so that the scanner can perform Cloud Functions source-code reads via the `OutpostServerlessScannerConnectorRole` without requiring a long-lived service-account key.
