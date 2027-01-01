# Service Account User (roles/iam.serviceAccountUser)
> Review the Google Cloud role that Cortex uses to start VMs with the outpost service accounts.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/roles-iam-serviceaccountuser, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/roles-iam-serviceaccountuser, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/roles-iam-serviceaccountuser, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/roles-iam-serviceaccountuser, data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/roles-iam-serviceaccountuser

Google Cloud predefined role that lets Cortex start VMs that run as the scanner and proxy service accounts. Each VM then has only the permissions of its own service account.

Created: For every outpost.
Assigned to: The Cortex service account (`cortex-engine`).
Assignment scope: The scanner service accounts (`scan-runner`, `dspm-scan-runner`, `registry-scan-runner`, and `scanner-of-runner`) and the proxy service account (`outpost-proxy`) only.
Used by: Cortex, to start scanner and proxy VMs.

**Note:**
**Note:** If **Outpost networking** is set to **Egress routing off**, the outpost has no proxy VM, so the template doesn't create the `outpost-proxy` service account.

**`roles/iam.serviceAccountUser` permissions:**

| Permission | Purpose |
|---|---|
| `roles/iam.serviceAccountUser` | Act as a service account. This permission enables Cortex to launch Compute instances with specific service account identities, such as the scan runner or proxy, ensuring they have the precise permissions needed for their tasks. |
