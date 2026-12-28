---
description: >-
  Review the Google Cloud Platform (GCP) DSPM permissions that Cortex XDR
  requests during cloud onboarding, organized by role and policy.
tags:
  - cortex-xdr
---

# DSPM permissions

These permissions allow Cortex XDR to discover and classify data stored in BigQuery, Bigtable, Cloud SQL, and Cloud Storage by reading table data, creating temporary backups, and downloading artifacts from Artifact Registry. They are bundled into three custom roles created during onboarding in your Google Cloud environment. `DSPMConnectorRole` is used by the Cortex XDR service account to enumerate and prepare data resources, `DSPMOutpostRole` is used by the Cortex XDR outpost scanner to read and classify data content, and `OutpostDSPMScannerConnectorRole` is used by the off-host scanner service account to perform isolated Bigtable read operations.

The following table lists the roles and policies that Cortex XDR uses for DSPM:

| Role or policy                                                                                                                                 | Description                                                                                                                                                                                                                                                                                                   |
| ---------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [DSPMConnectorRole](dspm/dspmconnectorrole)                                                                                                    | –                                                                                                                                                                                                                                                                                                             |
| [DSPMOutpostRole](dspm/dspmoutpostrole)                                                                                                        | –                                                                                                                                                                                                                                                                                                             |
| [OutpostDSPMScannerConnectorRole](dspm/outpostdspmscannerconnectorrole)                                                                        | –                                                                                                                                                                                                                                                                                                             |
| [roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)](dspm/roles-iam-serviceaccounttokencreator-built-in-role-managed-by-gcp) | Allows the Cortex XDR DSPM scanner to create short-lived OAuth tokens for the outpost scanner service account, so that the DSPM scanner can perform Bigtable row reads and other data-classification operations via the `OutpostDSPMScannerConnectorRole` without requiring a long-lived service-account key. |
| [roles/storage.objectViewer (Built-in role, managed by GCP)](dspm/roles-storage-objectviewer-built-in-role-managed-by-gcp)                     | Grants Cortex XDR read access to the data and metadata of objects in Cloud Storage buckets.                                                                                                                                                                                                                   |
