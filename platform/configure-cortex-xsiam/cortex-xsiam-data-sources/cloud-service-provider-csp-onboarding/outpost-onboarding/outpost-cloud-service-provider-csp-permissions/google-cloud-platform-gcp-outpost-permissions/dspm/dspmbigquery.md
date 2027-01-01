# DSPM BigQuery role (dspmBigQuery_{suffix})
> Review the Google Cloud permissions that Cortex uses to scan BigQuery data in an outpost.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/dspmbigquery, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/dspmbigquery, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/dspmbigquery, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/dspmbigquery, data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/dspmbigquery

Custom IAM role that lets Cortex run BigQuery jobs in the outpost project. The jobs export data so that DSPM can scan it.

Created: For every outpost.
Assigned to: The Cortex service account (`cortex-engine`).
Assignment scope: Outpost project only.
Used by: Cortex, to export BigQuery data for DSPM scans.

**`dspmBigQuery_{suffix}` permissions:**

| Permission | Purpose |
|---|---|
| `bigquery.jobs.create` | Create an export job. This allows the outpost to transfer data from BigQuery to Google Cloud Storage (GCS). This is necessary to facilitate efficient data scanning and classification by moving data to a temporary staging area for analysis without impacting the live dataset. |
