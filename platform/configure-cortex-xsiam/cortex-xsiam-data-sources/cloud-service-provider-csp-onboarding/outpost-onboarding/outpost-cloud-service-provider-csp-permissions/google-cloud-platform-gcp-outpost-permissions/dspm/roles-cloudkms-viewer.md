# Cloud KMS Viewer (roles/cloudkms.viewer)
> Review the Google Cloud role that Cortex uses to read information about encryption keys in an outpost.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/roles-cloudkms-viewer, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/roles-cloudkms-viewer, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/roles-cloudkms-viewer, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/roles-cloudkms-viewer, data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/roles-cloudkms-viewer

Google Cloud predefined role that lets Cortex read information about the Cloud KMS keys and key rings in the outpost project. The role is read-only.

Created: For every outpost.
Assigned to: The Cortex service account (`cortex-engine`).
Assignment scope: Outpost project only.
Used by: Cortex, to find the encryption keys for DSPM scans.

**`roles/cloudkms.viewer` permissions:**

| Permission | Purpose |
|---|---|
| `roles/cloudkms.viewer` | Read metadata of cryptographic keys and key rings. This allows the scanner VM to identify and validate the keys required for encryption operations, ensuring the correct keys are used for data protection. |
