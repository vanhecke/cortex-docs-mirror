# roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)
> Review the Google Cloud Platform (GCP) permissions that Cortex Data Security requests for the roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP) in the Registry Scan capability.
Applies to: DSPM
src: data-security-documentation/onboard-and-configure/csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/registry-scan/roles-iam-serviceaccounttokencreator-built-in-role-managed-by-gcp

(Built-in role, managed by GCP)

[shared B0033]

**Grantee:** The Cortex Data Security registry scanner service account.

**Purpose:** Allows the Cortex Data Security registry scanner to create short-lived OAuth tokens for the outpost scanner service account, so that the scanner can pull Artifact Registry container images via the `OutpostRegistryScannerConnectorRole` without requiring a long-lived service-account key.
