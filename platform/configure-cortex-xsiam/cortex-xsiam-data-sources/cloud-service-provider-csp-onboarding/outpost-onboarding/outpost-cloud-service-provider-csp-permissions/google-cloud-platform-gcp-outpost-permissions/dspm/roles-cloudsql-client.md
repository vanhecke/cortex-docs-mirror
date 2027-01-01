# Cloud SQL Client (roles/cloudsql.client)
> Review the Google Cloud role that the Cortex DSPM scanner uses to connect to Cloud SQL in an outpost.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/roles-cloudsql-client, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/roles-cloudsql-client, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/roles-cloudsql-client, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/roles-cloudsql-client, data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/roles-cloudsql-client

Google Cloud predefined role that lets the DSPM scanner connect to the Cloud SQL instances in the outpost project.

Created: For every outpost.
Assigned to: The DSPM scanner service account (`dspm-scan-runner`).
Assignment scope: Outpost project only.
Used by: The DSPM scanner VMs, to connect to the databases that they scan.

**`roles/cloudsql.client` permissions:**

| Permission | Purpose |
|---|---|
| `roles/cloudsql.client` | Connect to and execute data operations on Cloud SQL databases. This allows the scanner to authenticate and interact with Cloud SQL instances to perform security assessments and data classification. |
