# CortexPlatformCloudViewer

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Google Cloud Platform onboarding > Google Cloud Platform (GCP) provider permissions > Discovery Engine permissions > CortexPlatformCloudViewer
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/discovery-engine/cortexplatformcloudviewer
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/discovery-engine/cortexplatformcloudviewer
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/discovery-engine/cortexplatformcloudviewer
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/discovery-engine/cortexplatformcloudviewer
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/discovery-engine/cortexplatformcloudviewer
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Google Cloud Platform (GCP) permissions that Cortex XSIAM requests for the CortexPlatformCloudViewer role in the Discovery Engine capability.

Each permission in this role applies only to the Google Cloud resource type named in it.

| Permission | Purpose |
| --- | --- |
| accesscontextmanager.accessLevels.list | List Access Context Manager (GCP ACM) access levels. Cortex XSIAM uses this permission to inventory access policies and perimeters to assess the security posture of the network boundary. |
| accesscontextmanager.accessPolicies.list | List Access Context Manager (GCP ACM) policies. Cortex XSIAM uses this permission to retrieve organization-level access policies for security compliance monitoring. |
| accesscontextmanager.servicePerimeters.list | List Access Context Manager (GCP ACM) service perimeters. Cortex XSIAM uses this permission to map service perimeters and identify potential data exfiltration risks. |
| aiplatform.batchPredictionJobs.list | List AI Platform batch prediction jobs. Cortex XSIAM uses this permission to inventory AI workloads and monitor for anomalous or unauthorized batch processing activities. |
| aiplatform.nasJobs.list | List AI Platform Neural Architecture Search (NAS) jobs. Cortex XSIAM uses this permission to discover and audit AI model search jobs within the environment. |
| analyticshub.dataExchanges.list | List Analytics Hub data exchanges. Cortex XSIAM uses this permission to identify data sharing configurations and assess risks associated with external data exchange. |
| analyticshub.listings.getIamPolicy | Retrieve the IAM policy for Analytics Hub listings. Cortex XSIAM uses this permission to analyze access controls on data listings and detect overly permissive configurations. |
| analyticshub.listings.list | List Analytics Hub listings. Cortex XSIAM uses this permission to inventory published data listings and verify their visibility settings. |
| apigateway.apis.list | List API Gateway APIs for asset discovery. |
| apigateway.locations.get | Get API Gateway location information for asset discovery. |
| backupdr.backupPlanAssociations.list | List Backup DR plan associations for asset discovery. |
| backupdr.backupPlans.list | List Backup DR plans for asset discovery. |
| backupdr.backupVaults.list | List Backup DR vaults for asset discovery. |
| baremetalsolution.instances.list | List Bare Metal Solution instances. Cortex XSIAM uses this permission to discover bare metal compute resources and include them in the comprehensive asset inventory. |
| baremetalsolution.luns.list | List Bare Metal Solution LUNs (Logical Unit Numbers). Cortex XSIAM uses this permission to inventory storage resources associated with bare metal instances. |
| baremetalsolution.networks.list | List Bare Metal Solution networks. Cortex XSIAM uses this permission to map the network topology of bare metal environments for security assessment. |
| baremetalsolution.nfsshares.list | List Bare Metal Solution NFS shares. Cortex XSIAM uses this permission to inventory network file storage and check for insecure configurations. |
| baremetalsolution.volumes.list | List Bare Metal Solution volumes. Cortex XSIAM uses this permission to discover storage volumes attached to bare metal instances. |
| bigquery.bireservations.get | Retrieve BigQuery BI Engine reservation configurations. Cortex XSIAM uses this permission to understand capacity allocations for security posture management and data classification. |
| bigquery.dataPolicies.list | List BigQuery data policies for security posture. |
| bigquery.reservations.list | List BigQuery reservations for asset discovery. |
| bigquery.tables.get | Retrieve metadata for BigQuery tables. Cortex XSIAM uses this permission to inventory data warehouse assets and assess their schema and configuration settings for classification purposes. |
| bigtable.appProfiles.list | List Bigtable app profiles for asset discovery. |
| bigtable.backups.getIamPolicy | Get IAM policy on Bigtable backups for security posture. |
| bigtable.backups.list | List Bigtable backups for asset discovery. |
| bigtable.clusters.list | List Bigtable clusters for asset discovery. |
| bigtable.instances.get | Get Bigtable instance metadata for asset discovery. |
| bigtable.instances.getIamPolicy | Get IAM policy on Bigtable instances for security posture. |
| bigtable.instances.list | List Bigtable instances for asset discovery. |
| clientauthconfig.clients.listWithSecrets | List OAuth client authentication configurations with their client secrets. Cortex XSIAM retains only the client configuration metadata and a non-reversible representation of each secret. The secret value itself is not persisted and is not used to authenticate as the OAuth client. The retained representation is used to detect exposure of the same secret elsewhere in your environment (Secret Management and Attack Path). |
| cloudscheduler.jobs.list | List Cloud Scheduler jobs. Cortex XSIAM uses this permission to discover scheduled tasks and monitor for unauthorized or suspicious automated jobs. |
| cloudsecurityscanner.scans.list | List Cloud Security Scanner scans. Cortex XSIAM uses this permission to retrieve results from existing security scans and correlate them with other security findings. |
| cloudtasks.queues.list | List Cloud Tasks queues. Cortex XSIAM uses this permission to inventory task queues and assess the security of asynchronous task execution flows. |
| cloudtasks.tasks.list | List Cloud Tasks for asset discovery. |
| composer.imageversions.list | List Cloud Composer image versions. Cortex XSIAM uses this permission to check for outdated or vulnerable environment images in managed Airflow instances. |
| compute.reservations.getIamPolicy | Retrieve the IAM policy for Compute Engine reservations. Cortex XSIAM uses this permission to analyze access controls on reserved compute capacity. |
| connectors.customConnectors.list | List custom connectors for asset discovery. |
| connectors.endpointAttachments.list | List connector endpoint attachments for asset discovery. |
| connectors.locations.list | List connector locations for asset discovery. |
| connectors.managedZones.list | List connector managed zones for asset discovery. |
| connectors.providers.list | List connector providers for asset discovery. |
| datacatalog.catalogs.searchAll | Search all Data Catalog entries for asset discovery. |
| dataflow.jobs.list | List Dataflow jobs for asset discovery. |
| datamigration.connectionprofiles.getIamPolicy | Retrieve the IAM policy for data migration connection profiles. Cortex XSIAM uses this permission to audit access permissions on database connection credentials. |
| datamigration.connectionprofiles.list | List data migration connection profiles. Cortex XSIAM uses this permission to inventory database connection settings used in migration workflows. |
| datamigration.conversionworkspaces.getIamPolicy | Retrieve the IAM policy for data migration conversion workspaces. Cortex XSIAM uses this permission to assess security controls on database schema conversion environments. |
| datamigration.conversionworkspaces.list | List data migration conversion workspaces. Cortex XSIAM uses this permission to discover active database conversion projects and their associated resources. |
| datamigration.migrationjobs.getIamPolicy | Retrieve the IAM policy for data migration jobs. Cortex XSIAM uses this permission to ensure that only authorized users can manage critical database migration tasks. |
| datamigration.migrationjobs.list | List data migration jobs. Cortex XSIAM uses this permission to monitor ongoing database migrations and identify potential security risks during data transfer. |
| datamigration.privateconnections.getIamPolicy | Retrieve the access policy for Database Migration Service private connections. Cortex XSIAM uses this permission to verify that private connectivity is securely configured. |
| datamigration.privateconnections.list | List data migration private connections. Cortex XSIAM uses this permission to inventory private network paths established for database migrations. |
| datapipelines.pipelines.list | List Data Pipelines for asset discovery. |
| dataproc.batches.list | List Dataproc batches for asset discovery. |
| dataproc.sessions.list | List Dataproc sessions for asset discovery. |
| dataproc.sessionTemplates.list | List Dataproc session templates for asset discovery. |
| deploymentmanager.deployments.getIamPolicy | Retrieve the IAM policy for Deployment Manager deployments. Cortex XSIAM uses this permission to analyze access controls on infrastructure-as-code deployments. |
| firebaserules.rulesets.get | Retrieve Firebase security rulesets. Cortex XSIAM uses this permission to inspect the rules governing access to Firebase data and storage. |
| iam.workforcePools.list | List workforce identity pools. Cortex XSIAM uses this permission to discover external identity configurations and assess federation security. |
| iam.workloadIdentityPoolProviders.list | List workload identity pool providers. Cortex XSIAM uses this permission to inventory external identity providers federated with Google Cloud resources. |
| iam.workloadIdentityPools.list | List workload identity pools. Cortex XSIAM uses this permission to identify and audit configurations for workload identity federation. |
| iap.projects.getSettings | Get IAP project settings for security posture. |
| logging.cmekSettings.get | Retrieve CMEK (Customer-Managed Encryption Key) settings for logging. Cortex XSIAM uses this permission to verify that logs are encrypted according to compliance requirements. |
| looker.instances.list | List Looker instances for asset discovery. |
| networkservices.meshes.getIamPolicy | Retrieve the IAM policy for service meshes. Cortex XSIAM uses this permission to audit access controls on application networking infrastructure. |
| notebooks.locations.list | List locations available for Vertex AI Notebooks. Cortex XSIAM uses this permission to map regional deployments of notebook instances. |
| notebooks.schedules.list | List schedules for Vertex AI Notebooks. Cortex XSIAM uses this permission to monitor automated execution of notebook environments. |
| osconfig.patchDeployments.list | List OS Config patch deployments for posture assessment. |
| osconfig.projectFeatureSettings.get | Get OS Config project feature settings for posture assessment. |
| pubsub.subscriptions.getIamPolicy | Retrieve the IAM policy for Pub/Sub subscriptions. Cortex XSIAM uses this permission to analyze access controls on message subscriptions and detect insecure configurations. |
| pubsub.topics.getIamPolicy | Retrieve the IAM policy for Pub/Sub topics. Cortex XSIAM uses this permission to audit who can publish or manage messaging topics. |
| redis.clusters.list | List Redis clusters for asset discovery. |
| resourcemanager.folders.get | Retrieve metadata for folders. Cortex XSIAM uses this permission to map the resource hierarchy and understand the organizational structure. |
| resourcemanager.folders.getIamPolicy | Retrieve the IAM policy for folders. Cortex XSIAM uses this permission to analyze inherited permissions and access controls at the folder level. |
| resourcemanager.organizations.get | Retrieve metadata for the organization. Cortex XSIAM uses this permission to validate the root of the resource hierarchy and organizational settings. |
| resourcemanager.organizations.getIamPolicy | Retrieve the IAM policy for the organization. Cortex XSIAM uses this permission to audit organization-wide access controls and detect excessive privileges. |
| resourcemanager.projects.get | Get project metadata for asset inventory. |
| resourcemanager.projects.list | List projects within the organization. Cortex XSIAM uses this permission to discover all projects in scope for security monitoring and asset inventory. |
| resourcemanager.tagKeys.list | List tag keys. Cortex XSIAM uses this permission to inventory available tags for resource categorization and policy enforcement. |
| run.jobs.getIamPolicy | Retrieve the IAM policy for Cloud Run jobs. Cortex XSIAM uses this permission to analyze access controls on serverless jobs and identify security gaps. |
| run.jobs.list | List Cloud Run jobs. Cortex XSIAM uses this permission to inventory serverless job definitions and monitor their configuration. |
| run.services.list | List Cloud Run services. Cortex XSIAM uses this permission to discover active serverless services and assess their exposure. |
| servicemanagement.services.bind | Bind managed services for service inventory and posture assessment. |
| servicemanagement.services.getIamPolicy | Get IAM policy on managed services for security posture. |
| serviceusage.services.use | Use Google Cloud services as the API consumer in a project. This permission is required by Google's Service Usage API to make calls to enabled services when the calling identity (a service account) is hosted in a different project than the target project. It does not grant access to any resource data. Access to data is controlled by the individual service-specific permissions listed in this table. |
| storage.buckets.get | Retrieves metadata of a Cloud Storage bucket. Cortex XSIAM uses this permission to analyze bucket configurations, such as encryption and logging settings. |
| storage.buckets.getIamPolicy | Retrieves the IAM policy of a Cloud Storage bucket. Cortex XSIAM uses this permission to assess bucket access controls and detect public or overly permissive settings. |
| storage.buckets.list | Lists Cloud Storage buckets. Cortex XSIAM uses this permission to discover all storage containers in the project for inventory and security monitoring. |
| storage.buckets.listEffectiveTags | List effective tags on Cloud Storage buckets. Cortex XSIAM uses this permission to verify tag inheritance and policy enforcement on storage assets. |
| storage.buckets.listTagBindings | List tag bindings on Cloud Storage buckets. Cortex XSIAM uses this permission to audit direct tag assignments for asset management and security policy compliance. |
| storage.objects.getIamPolicy | Retrieves the IAM policy of Cloud Storage objects. Cortex XSIAM uses this permission to analyze fine-grained access controls on individual files and detect security risks. |
| tpu.nodes.list | List TPU nodes for asset discovery. |
