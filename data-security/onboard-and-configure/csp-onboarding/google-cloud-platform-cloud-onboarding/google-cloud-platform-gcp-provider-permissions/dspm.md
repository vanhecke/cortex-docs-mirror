---
description: >-
  Review the Google Cloud Platform (GCP) DSPM permissions that Cortex Data
  Security requests during cloud onboarding, organized by role and policy.
tags:
  - cortex-data-security
---

# DSPM permissions

These permissions allow Cortex Data Security to discover and classify data stored in BigQuery, Bigtable, Cloud SQL, and Cloud Storage by reading table data, creating temporary backups, and downloading artifacts from Artifact Registry. They are bundled into three custom roles created during onboarding in your Google Cloud environment. `DSPMConnectorRole` is used by the Cortex Data Security service account to enumerate and prepare data resources, `DSPMOutpostRole` is used by the Cortex Data Security outpost scanner to read and classify data content, and `OutpostDSPMScannerConnectorRole` is used by the off-host scanner service account to perform isolated Bigtable read operations.

The following table lists the roles and policies that Cortex Data Security uses for DSPM:

| Role or policy                                                                                                                                 | Description                     |
| ---------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| [DSPMConnectorRole](dspm/dspmconnectorrole)                                                                                                    | –                               |
| [DSPMOutpostRole](dspm/dspmoutpostrole)                                                                                                        | –                               |
| [OutpostDSPMScannerConnectorRole](dspm/outpostdspmscannerconnectorrole)                                                                        | –                               |
| [roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)](dspm/roles-iam-serviceaccounttokencreator-built-in-role-managed-by-gcp) | (Built-in role, managed by GCP) |
| [roles/storage.objectViewer (Built-in role, managed by GCP)](dspm/roles-storage-objectviewer-built-in-role-managed-by-gcp)                     | (Built-in role, managed by GCP) |
