# roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)

Path: Cortex Data Security Documentation > Onboard and configure > Cloud service provider (CSP) onboarding > Google Cloud Platform cloud onboarding > Google Cloud Platform (GCP) provider permissions > Discovery Engine permissions > roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/discovery-engine/roles-iam-serviceaccounttokencreator-built-in-role-managed-by-gcp
Products: cortex-data-security
Summary: Review the Google Cloud Platform (GCP) permissions that Cortex Data Security requests for the roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP) in the Discovery Engine capability.
(Built-in role, managed by GCP)

**Binding scope:** The single `cortex_service_account` (Cortex Data Security platform service account, named `crtx-<resource_suffix>` in the host project). The binding is created as a Terraform `google_service_account_iam_member` resource and is **not** propagated to the organization, folder, or project.

**Grantee:** The Cortex Data Security outpost service account.

**Purpose:** Allows the Cortex Data Security outpost service account to create short-lived OAuth tokens for the platform service account, so that the outpost can perform delegated Discovery Engine API calls without requiring a long-lived service-account key.
