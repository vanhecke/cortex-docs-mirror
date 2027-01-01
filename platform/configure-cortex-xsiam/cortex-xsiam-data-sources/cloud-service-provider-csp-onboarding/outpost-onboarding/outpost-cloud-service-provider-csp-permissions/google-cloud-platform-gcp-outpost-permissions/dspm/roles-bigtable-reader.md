# Bigtable Reader (roles/bigtable.reader)
> Review the Google Cloud role that the Cortex DSPM scanner uses to read Bigtable data in an outpost.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/roles-bigtable-reader, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/roles-bigtable-reader, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/roles-bigtable-reader, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/roles-bigtable-reader, data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/roles-bigtable-reader

Google Cloud predefined role that lets the DSPM scanner read Bigtable tables in the outpost project. The role is read-only.

Created: For every outpost.
Assigned to: The DSPM scanner service account (`dspm-scan-runner`).
Assignment scope: Outpost project only.
Used by: The DSPM scanner VMs, to read Bigtable data.

**`roles/bigtable.reader` permissions:**

| Permission | Purpose |
|---|---|
| `roles/bigtable.reader` | Read all data and metadata from Bigtable tables. This permission enables Data Security Posture Management (DSPM) scanners to access and classify data residing in Bigtable instances within the customer environment. |
