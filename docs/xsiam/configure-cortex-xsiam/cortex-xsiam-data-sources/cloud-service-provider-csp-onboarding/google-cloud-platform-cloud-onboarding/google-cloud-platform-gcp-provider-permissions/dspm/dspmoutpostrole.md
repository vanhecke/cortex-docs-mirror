# DSPMOutpostRole

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Google Cloud Platform onboarding > Google Cloud Platform (GCP) provider permissions > DSPM permissions > DSPMOutpostRole
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/dspm/dspmoutpostrole
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/dspm/dspmoutpostrole
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/dspm/dspmoutpostrole
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/dspm/dspmoutpostrole
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/dspm/dspmoutpostrole
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Google Cloud Platform (GCP) permissions that Cortex XSIAM requests for the DSPMOutpostRole role in the DSPM capability.

The following table lists the permissions in the `DSPMOutpostRole` role and their purposes:

| Permission | Purpose |
| --- | --- |
| bigquery.bireservations.get | Retrieve BigQuery BI Engine reservation configurations. Cortex XSIAM uses this permission to understand capacity allocations for security posture management and data classification. |
| bigquery.capacityCommitments.get | Retrieve BigQuery capacity commitment details. Cortex XSIAM uses this permission to analyze slot reservations and infrastructure settings for data security assessment. |
| bigquery.capacityCommitments.list | List BigQuery capacity commitments. Cortex XSIAM uses this permission to discover capacity commitments for comprehensive infrastructure inventory and classification. |
| bigquery.config.get | Retrieve BigQuery project-level configurations. Cortex XSIAM uses this permission to analyze settings and configurations for security posture assessment. |
| bigquery.datasets.get | Retrieve BigQuery dataset metadata. Cortex XSIAM uses this permission to access dataset configurations, such as access controls and encryption settings, for data security assessment. |
| bigquery.datasets.getIamPolicy | Retrieve IAM policies for BigQuery datasets. Cortex XSIAM uses this permission to analyze access controls and permissions for data security posture management. |
| bigquery.models.getData | Retrieve BigQuery ML model data. Cortex XSIAM uses this permission to access and inspect ML model contents for security scanning and data classification. |
| bigquery.models.getMetadata | Retrieve BigQuery ML model metadata. Cortex XSIAM uses this permission to access model configurations and properties for security assessment. |
| bigquery.models.list | List BigQuery ML models. Cortex XSIAM uses this permission to discover and inventory ML models for comprehensive data security assessment. |
| bigquery.routines.get | Retrieve BigQuery routine definitions. Cortex XSIAM uses this permission to analyze stored procedures and functions for security assessment and classification. |
| bigquery.routines.list | List BigQuery routines. Cortex XSIAM uses this permission to discover stored procedures and functions for data asset inventory and classification. |
| bigquery.tables.export | Export BigQuery table data. Cortex XSIAM uses this permission to extract data samples for sensitive data classification and security scanning. |
| bigquery.tables.get | Retrieves BigQuery table metadata. Cortex XSIAM uses this permission to access table schemas and configurations for data security assessment. |
| bigquery.tables.getData | Retrieve BigQuery table data. Cortex XSIAM uses this permission to access and inspect table contents for sensitive data discovery and classification. |
| bigquery.tables.getIamPolicy | Retrieve IAM policies for BigQuery tables. Cortex XSIAM uses this permission to analyze fine-grained access controls and permissions for data security posture management. |
| bigquery.tables.list | List BigQuery tables. Cortex XSIAM uses this permission to discover and inventory tables for comprehensive data classification and security assessment. |
| bigtable.backups.get | Retrieve Bigtable backup metadata. Cortex XSIAM uses this permission on the outpost service account to verify backup status and properties before classification scans. |
| bigtable.backups.list | List Bigtable backups. Cortex XSIAM uses this permission on the outpost service account to discover available backups for data security posture management. |
| bigtable.backups.restore | Restore Bigtable backups. Cortex XSIAM uses this permission to restore backups to temporary tables for secure data scanning and classification. |
| bigtable.tables.list | List Bigtable tables. Cortex XSIAM uses this permission to discover and inventory tables for comprehensive data asset classification. |
| cloudsql.backupRuns.get | Retrieve Cloud SQL backup run metadata. Cortex XSIAM uses this permission to access backup status and details for data security assessment. |
