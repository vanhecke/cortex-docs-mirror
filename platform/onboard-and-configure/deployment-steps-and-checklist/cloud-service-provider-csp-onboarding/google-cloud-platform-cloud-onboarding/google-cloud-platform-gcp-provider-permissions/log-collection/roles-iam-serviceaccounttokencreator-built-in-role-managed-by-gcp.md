# roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)
> Review the Google Cloud Platform (GCP) permissions that Cortex requests for the roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP) in the Log Collection capability.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/log-collection/roles-iam-serviceaccounttokencreator-built-in-role-managed-by-gcp, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/log-collection/roles-iam-serviceaccounttokencreator-built-in-role-managed-by-gcp

**Binding scope:** The single `auditlogs_service_account` (named `crtx-al-<resource_suffix>` in the host project). The binding is created as a Terraform `google_service_account_iam_member` resource and is **not** propagated to the organization, folder, or project.

**Grantee:** The Cortex SaaS audit-logs collector service account.

**Purpose:** Allows the Cortex SaaS audit-logs collector to create short-lived OAuth tokens for the audit-logs service account, so that the SaaS collector can pull from the Cortex-owned Pub/Sub subscription without requiring a long-lived service-account key.
