# Customer data bucket delete role (dspmDeleteCustomerDataStorage_{suffix})
> Review the Google Cloud permissions that Cortex uses to delete exported data from an outpost.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/dspmdeletecustomerdatastorage, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/dspmdeletecustomerdatastorage, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/dspmdeletecustomerdatastorage, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/dspmdeletecustomerdatastorage, data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/dspmdeletecustomerdatastorage

Custom IAM role that lets Cortex delete exported data from the outpost's customer data buckets. Cortex deletes the data as soon as it is no longer needed, instead of waiting for the bucket's lifecycle rule.

Created: For every outpost.
Assigned to: The Cortex service account (`cortex-engine`).
Assignment scope: The outpost's customer data buckets only.
Used by: Cortex, to remove exported data after DSPM scans.

**`dspmDeleteCustomerDataStorage_{suffix}` permissions:**

| Permission | Purpose |
|---|---|
| `storage.objects.delete` | Delete objects. This is used to remove temporary files, logs, or scan results from the artifact bucket once they have been processed or are no longer needed. |
