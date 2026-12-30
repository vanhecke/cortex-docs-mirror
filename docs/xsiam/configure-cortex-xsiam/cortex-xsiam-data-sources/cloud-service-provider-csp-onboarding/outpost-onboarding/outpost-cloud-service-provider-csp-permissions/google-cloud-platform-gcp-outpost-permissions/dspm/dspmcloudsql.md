# dspmCloudSql

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Outpost onboarding > Outpost Cloud Service Provider (CSP) permissions > Google Cloud Platform (GCP) outpost permissions > DSPM permissions > dspmCloudSql
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/dspmcloudsql
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/dspmcloudsql
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/dspmcloudsql
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/dspmcloudsql
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/dspmcloudsql
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Google Cloud Platform (GCP) outpost permissions that Cortex XSIAM requests for the dspmCloudSql role in the DSPM module.

The following GCP permissions are granted by the `dspmCloudSql` role.

| Permission | Description |
| --- | --- |
| `cloudsql.databases.create` | Create databases. This is performed as part of an instance restore operation. It allows the creation of a temporary database copy for safe scanning without impacting the live production database. |
| `cloudsql.databases.delete` | Delete databases. This is used to clean up temporary databases created for scanning once the analysis is complete, ensuring no residual data remains in the environment. |
| `cloudsql.databases.get` | Retrieve database details. This allows the system to verify the configuration and status of the database during the restore and scan operation to ensure it is ready for access. |
| `cloudsql.databases.list` | List databases. This provides visibility into the databases present on an instance, which is necessary for identifying targets for restore and scanning. |
| `cloudsql.databases.update` | Modify database properties. This is used during the instance restore operation to configure the temporary database correctly for access and scanning. |
| `cloudsql.instances.create` | Create a Cloud SQL instance. This is used to create a temporary instance for restoring backups. This enables analysis of the data in an isolated environment without affecting the production instance. |
| `cloudsql.instances.delete` | Delete Cloud SQL instances. This is a critical cleanup permission. It allows the removal of the temporary instance created for scanning once the task is finished. |
| `cloudsql.instances.get` | Retrieve instance details. This provides necessary metadata about the Cloud SQL instance to ensure it is ready for scanning or restore operations. |
| `cloudsql.instances.list` | List Cloud SQL instances. This allows the system to discover instances and verify the presence of the temporary instance created for scanning. |
| `cloudsql.instances.restoreBackup` | Restore a Cloud SQL instance from a backup. This is the core action for safe scanning. It allows Cortex to restore data to a new, temporary instance for analysis, leaving the source untouched. |
| `cloudsql.instances.update` | Modify Cloud SQL instance properties. This is used to configure the temporary instance, such as adjusting network settings to allow the scanner to connect. |
| `cloudsql.users.list` | List all users on a Cloud SQL instance. This is used to manage users on the temporary instance during the restore and scan process. |
| `cloudsql.users.update` | Modify user settings. This allows the system to update the password or permissions of the temporary user on the Cloud SQL instance to ensure access. |
