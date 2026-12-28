---
description: >-
  Review the Google Cloud Platform (GCP) permissions that Cortex Data Security
  requests for the DSPMConnectorRole role in the DSPM capability.
tags:
  - cortex-data-security
---

# DSPMConnectorRole

The following table lists the permissions in the `DSPMConnectorRole` role and their purposes:

| Permission                 | Purpose                                                                                                                                                                    |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| bigquery.tables.get        | Retrieves BigQuery table metadata. Cortex Data Security uses this permission to access table schemas and configurations for data security assessment.                      |
| bigquery.tables.list       | List BigQuery tables. Cortex Data Security uses this permission to discover and inventory tables for comprehensive data classification and security assessment.            |
| bigtable.backups.create    | Create Bigtable backups. Cortex Data Security uses this permission to generate temporary backups for secure data scanning without impacting production workloads.          |
| bigtable.backups.delete    | Delete Bigtable backups. Cortex Data Security uses this permission to clean up temporary backups created during the data security scanning process.                        |
| bigtable.backups.get       | Retrieve Bigtable backup metadata. Cortex Data Security uses this permission to access backup details and properties for data security assessment.                         |
| bigtable.backups.list      | List Bigtable backups. Cortex Data Security uses this permission to discover and inventory backups for standard cloud, outpost, and scanner-based deployments.             |
| bigtable.clusters.get      | Retrieve Bigtable cluster metadata. Cortex Data Security uses this permission to access cluster configurations and settings for data security assessment.                  |
| bigtable.clusters.list     | List Bigtable clusters. Cortex Data Security uses this permission to discover cluster deployments for infrastructure inventory and security assessment.                    |
| bigtable.instances.get     | Retrieve Bigtable instance metadata. Cortex Data Security uses this permission to access instance settings and configurations for data security assessment.                |
| bigtable.instances.list    | List Bigtable instances. Cortex Data Security uses this permission to discover and inventory database instances for comprehensive security assessment.                     |
| bigtable.tables.get        | Retrieve Bigtable table metadata. Cortex Data Security uses this permission to access table schemas and configurations for data security assessment.                       |
| bigtable.tables.list       | List Bigtable tables. Cortex Data Security uses this permission to discover and inventory tables for comprehensive data asset classification.                              |
| bigtable.tables.readRows   | Read Bigtable table rows for data security posture management (DSPM) data classification.                                                                                  |
| cloudsql.backupRuns.create | Create Cloud SQL backup runs. Cortex Data Security uses this permission to generate temporary backups for secure database scanning without impacting production workloads. |
| cloudsql.backupRuns.delete | Delete Cloud SQL backup runs. Cortex Data Security uses this permission to clean up temporary backups created during the data security scanning process.                   |
| cloudsql.backupRuns.get    | Retrieve Cloud SQL backup run metadata. Cortex Data Security uses this permission to access backup status and details for data security assessment.                        |
| cloudsql.backupRuns.list   | List Cloud SQL backup runs. Cortex Data Security uses this permission to discover and inventory backups for classification purposes.                                       |
