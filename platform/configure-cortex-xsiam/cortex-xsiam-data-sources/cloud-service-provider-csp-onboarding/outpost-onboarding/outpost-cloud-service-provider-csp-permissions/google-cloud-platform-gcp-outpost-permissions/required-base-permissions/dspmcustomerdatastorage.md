# Customer data bucket export role (dspmCustomerDataStorage_{suffix})
> Review the Google Cloud permissions that Cortex uses to export data for DSPM scans in an outpost.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/dspmcustomerdatastorage, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/dspmcustomerdatastorage, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/dspmcustomerdatastorage, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/dspmcustomerdatastorage, data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/dspmcustomerdatastorage

Custom IAM role that lets Google Cloud services write exported data to the outpost's customer data buckets. DSPM scans the exported data from the buckets.

Created: For every outpost.
Assigned to: The Cortex service account (`cortex-engine`).
Assignment scope: The outpost's customer data buckets only.
Used by: Google Cloud services that export data for DSPM scans.

**`dspmCustomerDataStorage_{suffix}` permissions:**

| Permission | Purpose |
|---|---|
| `storage.objects.delete` | Delete objects. This is used to remove temporary files, logs, or scan results from the artifact bucket once they have been processed or are no longer needed. |
