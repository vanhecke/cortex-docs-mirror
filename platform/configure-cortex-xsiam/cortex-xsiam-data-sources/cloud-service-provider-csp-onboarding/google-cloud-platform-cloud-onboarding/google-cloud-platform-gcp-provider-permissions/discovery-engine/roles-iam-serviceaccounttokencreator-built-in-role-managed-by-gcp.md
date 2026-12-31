# roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)
> Review the Google Cloud Platform (GCP) permissions that Cortex XSIAM requests for the roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP) in the Discovery Engine capability.
Applies to: XSIAM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/discovery-engine/roles-iam-serviceaccounttokencreator-built-in-role-managed-by-gcp

**Binding scope:** The single `cortex_service_account` (Cortex XSIAM platform service account, named `crtx-<resource_suffix>` in the host project). The binding is created as a Terraform `google_service_account_iam_member` resource and is **not** propagated to the organization, folder, or project.

**Grantee:** The Cortex XSIAM outpost service account.

**Purpose:** Allows the Cortex XSIAM outpost service account to create short-lived OAuth tokens for the platform service account, so that the outpost can perform delegated Discovery Engine API calls without requiring a long-lived service-account key.
