# DSPMConnectorRole

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Google Cloud Platform onboarding > Google Cloud Platform (GCP) provider permissions > DSPM permissions > DSPMConnectorRole
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/dspm/dspmconnectorrole
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/dspm/dspmconnectorrole
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/dspm/dspmconnectorrole
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/dspm/dspmconnectorrole
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/dspm/dspmconnectorrole
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Google Cloud Platform (GCP) permissions that Cortex XSIAM requests for the DSPMConnectorRole role in the DSPM capability.

The following table lists the permissions in the `DSPMConnectorRole` role and their purposes:

| Permission | Purpose |
| --- | --- |
| bigquery.tables.get | Retrieves BigQuery table metadata. Cortex XSIAM uses this permission to access table schemas and configurations for data security assessment. |
| bigquery.tables.list | List BigQuery tables. Cortex XSIAM uses this permission to discover and inventory tables for comprehensive data classification and security assessment. |
| bigtable.backups.create | Create Bigtable backups. Cortex XSIAM uses this permission to generate temporary backups for secure data scanning without impacting production workloads. |
| bigtable.backups.delete | Delete Bigtable backups. Cortex XSIAM uses this permission to clean up temporary backups created during the data security scanning process. |
| bigtable.backups.get | Retrieve Bigtable backup metadata. Cortex XSIAM uses this permission to access backup details and properties for data security assessment. |
| bigtable.backups.list | List Bigtable backups. Cortex XSIAM uses this permission to discover and inventory backups for standard cloud, outpost, and scanner-based deployments. |
| bigtable.clusters.get | Retrieve Bigtable cluster metadata. Cortex XSIAM uses this permission to access cluster configurations and settings for data security assessment. |
| bigtable.clusters.list | List Bigtable clusters. Cortex XSIAM uses this permission to discover cluster deployments for infrastructure inventory and security assessment. |
| bigtable.instances.get | Retrieve Bigtable instance metadata. Cortex XSIAM uses this permission to access instance settings and configurations for data security assessment. |
| bigtable.instances.list | List Bigtable instances. Cortex XSIAM uses this permission to discover and inventory database instances for comprehensive security assessment. |
| bigtable.tables.get | Retrieve Bigtable table metadata. Cortex XSIAM uses this permission to access table schemas and configurations for data security assessment. |
| bigtable.tables.list | List Bigtable tables. Cortex XSIAM uses this permission to discover and inventory tables for comprehensive data asset classification. |
| bigtable.tables.readRows | Read Bigtable table rows for data security posture management (DSPM) data classification. |
| cloudsql.backupRuns.create | Create Cloud SQL backup runs. Cortex XSIAM uses this permission to generate temporary backups for secure database scanning without impacting production workloads. |
| cloudsql.backupRuns.delete | Delete Cloud SQL backup runs. Cortex XSIAM uses this permission to clean up temporary backups created during the data security scanning process. |
| cloudsql.backupRuns.get | Retrieve Cloud SQL backup run metadata. Cortex XSIAM uses this permission to access backup status and details for data security assessment. |
| cloudsql.backupRuns.list | List Cloud SQL backup runs. Cortex XSIAM uses this permission to discover and inventory backups for classification purposes. |
