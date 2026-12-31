# DSPM permissions
> Review the Google Cloud Platform (GCP) DSPM permissions that Cortex Data Security requests during cloud onboarding, organized by role and policy.
Applies to: DSPM
src: data-security-documentation/onboard-and-configure/csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/dspm

These permissions allow Cortex Data Security to discover and classify data stored in BigQuery, Bigtable, Cloud SQL, and Cloud Storage by reading table data, creating temporary backups, and downloading artifacts from Artifact Registry. They are bundled into three custom roles created during onboarding in your Google Cloud environment. `DSPMConnectorRole` is used by the Cortex Data Security service account to enumerate and prepare data resources, `DSPMOutpostRole` is used by the Cortex Data Security outpost scanner to read and classify data content, and `OutpostDSPMScannerConnectorRole` is used by the off-host scanner service account to perform isolated Bigtable read operations.

The following table lists the roles and policies that Cortex Data Security uses for DSPM:

| Role or policy | Description |
|---|---|
| [DSPMConnectorRole](../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/dspm/dspmconnectorrole.md) | – |
| [DSPMOutpostRole](../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/dspm/dspmoutpostrole.md) | – |
| [OutpostDSPMScannerConnectorRole](../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/dspm/outpostdspmscannerconnectorrole.md) | – |
| [roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)](dspm/roles-iam-serviceaccounttokencreator-built-in-role-managed-by-gcp.md) | (Built-in role, managed by GCP) |
| [roles/storage.objectViewer (Built-in role, managed by GCP)](dspm/roles-storage-objectviewer-built-in-role-managed-by-gcp.md) | (Built-in role, managed by GCP) |
