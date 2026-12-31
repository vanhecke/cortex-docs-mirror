# DSPM permissions
> Review the Google Cloud Platform (GCP) DSPM permissions that Cortex XSIAM requests during cloud onboarding, organized by role and policy.
Applies to: XSIAM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/dspm

These permissions allow Cortex XSIAM to discover and classify data stored in BigQuery, Bigtable, Cloud SQL, and Cloud Storage by reading table data, creating temporary backups, and downloading artifacts from Artifact Registry. They are bundled into three custom roles created during onboarding in your Google Cloud environment. `DSPMConnectorRole` is used by the Cortex XSIAM service account to enumerate and prepare data resources, `DSPMOutpostRole` is used by the Cortex XSIAM outpost scanner to read and classify data content, and `OutpostDSPMScannerConnectorRole` is used by the off-host scanner service account to perform isolated Bigtable read operations.

The following table lists the roles and policies that Cortex XSIAM uses for DSPM:

| Role or policy | Description |
|---|---|
| [DSPMConnectorRole](dspm/dspmconnectorrole.md) | – |
| [DSPMOutpostRole](dspm/dspmoutpostrole.md) | – |
| [OutpostDSPMScannerConnectorRole](dspm/outpostdspmscannerconnectorrole.md) | – |
| [roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)](dspm/roles-iam-serviceaccounttokencreator-built-in-role-managed-by-gcp.md) | Allows the Cortex XSIAM DSPM scanner to create short-lived OAuth tokens for the outpost scanner service account, so that the DSPM scanner can perform Bigtable row reads and other data-classification operations via the `OutpostDSPMScannerConnectorRole` without requiring a long-lived service-account key. |
| [roles/storage.objectViewer (Built-in role, managed by GCP)](dspm/roles-storage-objectviewer-built-in-role-managed-by-gcp.md) | Grants Cortex XSIAM read access to the data and metadata of objects in Cloud Storage buckets. |
