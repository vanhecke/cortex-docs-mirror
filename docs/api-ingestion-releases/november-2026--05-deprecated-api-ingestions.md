# November 2026

Path: API Ingestion > November 2026
Source: https://cortex-docs.paloaltonetworks.com/api-ingestion-releases/november-2026
Products: cortex-cloud, cortex-cloud-runtime, cortex-cloud-posture, cortex-xsiam
Part: 5 of 5
**GCP**
- RIT Name: gcloud-gke-backup-restore-plan
- Service: gkebackup
- Permission Required: gkebackup.restorePlans.list
- Asset Type ID: GCLOUD_GKE_BACKUP_RESTORE_PLAN
- Action: gkebackup.projects.locations.restorePlans.list

**GCP**
- RIT Name: gcloud-iam-service-accounts-list
- Service: cloudidentityv1
- Permission Required: cloudidentity.groups.memberships.list
- Asset Type ID: GOOGLE_CLOUD_IAM_SERVICE_ACCOUNT
- Action: cloudidentity.groups.memberships.searchDirectGroups

**GCP**
- RIT Name: gcloud-iam-service-accounts-list
- Service: iamv1
- Permission Required: iam.serviceAccounts.getIamPolicy
- Asset Type ID: GOOGLE_CLOUD_IAM_SERVICE_ACCOUNT
- Action: iam.projects.serviceAccounts.getIamPolicy

**GCP**
- RIT Name: gcloud-iam-service-accounts-list
- Service: iamv1
- Permission Required: iam.serviceAccounts.list
- Asset Type ID: GOOGLE_CLOUD_IAM_SERVICE_ACCOUNT
- Action: iam.projects.serviceAccounts.list

**GCP**
- RIT Name: gcloud-netapp-storage-pool
- Service: netapp
- Permission Required: netapp.storagePools.list
- Asset Type ID: GCLOUD_NETAPP_STORAGE_POOL
- Action: netapp.projects.locations.storagePools.list

**GCP**
- RIT Name: gcloud-netapp-volume
- Service: netapp
- Permission Required: netapp.volumes.list
- Asset Type ID: GCLOUD_NETAPP_VOLUME
- Action: netapp.projects.locations.volumes.list

**GCP**
- RIT Name: gcloud-psc-connection-policy
- Service: networkconnectivity
- Permission Required: networkconnectivity.serviceConnectionPolicies.list
- Asset Type ID: GCLOUD_PSC_CONNECTION_POLICY
- Action: networkconnectivity.projects.locations.serviceConnectionPolicies.list

**GCP**
- RIT Name: gcloud-psc-network-attachment
- Service: compute
- Permission Required: compute.networkAttachments.getIamPolicy
- Asset Type ID: GCLOUD_PSC_NETWORK_ATTACHMENT
- Action: compute.networkAttachments.getIamPolicy

**GCP**
- RIT Name: gcloud-psc-network-attachment
- Service: compute
- Permission Required: compute.networkAttachments.list
- Asset Type ID: GCLOUD_PSC_NETWORK_ATTACHMENT
- Action: compute.networkAttachments.list

**GCP**
- RIT Name: gcloud-psc-service-attachment
- Service: compute
- Permission Required: compute.serviceAttachments.get
- Asset Type ID: GCLOUD_PSC_SERVICE_ATTACHMENT
- Action: —

**GCP**
- RIT Name: gcloud-psc-service-attachment
- Service: compute
- Permission Required: compute.serviceAttachments.list
- Asset Type ID: GCLOUD_PSC_SERVICE_ATTACHMENT
- Action: compute.serviceAttachments.list

**GCP**
- RIT Name: gcloud-pubsub-snapshot
- Service: cloudassetv1
- Permission Required: cloudasset.assets.searchAllIamPolicies
- Asset Type ID: GOOGLE_PUBSUB_SNAPSHOT
- Action: cloudasset.searchAllIamPolicies

**GCP**
- RIT Name: gcloud-pubsub-snapshot
- Service: pubsubv1
- Permission Required: pubsub.snapshots.list
- Asset Type ID: GOOGLE_PUBSUB_SNAPSHOT
- Action: pubsub.projects.snapshots.list

**GCP**
- RIT Name: gcloud-vertex-ai-aiplatform-garden-model
- Service: publishers
- Permission Required: publishers.models.list
- Asset Type ID: VERTEX_AI_AIPLATFORM_GARDEN_MODEL
- Action: aiplatform.publishers.models.list

**GCP**
- RIT Name: gcloud-vertex-ai-aiplatform-reasoning-engine
- Service: aiplatform
- Permission Required: aiplatform.reasoningEngines.getIamPolicy
- Asset Type ID: GCLOUD_VERTEX_AI_AIPLATFORM_REASONING_ENGINE
- Action: aiplatform.projects.locations.reasoningEngines.getIamPolicy

**GCP**
- RIT Name: gcloud-vertex-ai-aiplatform-reasoning-engine
- Service: aiplatform
- Permission Required: aiplatform.reasoningEngines.list
- Asset Type ID: GCLOUD_VERTEX_AI_AIPLATFORM_REASONING_ENGINE
- Action: aiplatform.projects.locations.reasoningEngines.list

**GCP**
- RIT Name: gcloud-vertex-ai-workbench-instance
- Service: notebooks
- Permission Required: notebooks.instances.getIamPolicy
- Asset Type ID: WORKBENCH_INSTANCE
- Action: notebooks.projects.locations.instances.getIamPolicy

**GCP**
- RIT Name: gcloud-vertex-ai-workbench-instance
- Service: notebooks
- Permission Required: notebooks.instances.list
- Asset Type ID: WORKBENCH_INSTANCE
- Action: notebooks.projects.locations.instances.list

## Deprecated API Ingestions

These Cortex Cloud API ingestions were deprecated in the November 2026 release and are no longer collected. If you granted permissions solely for these ingestions, you can revoke them. For the complete list of current API ingestions see the Cortex Cloud Discovery Catalog.

**Alibaba Cloud**
- RIT Name: alibaba-cloud-rds-instance
- Service: rds
- Permission Required: rds:DescribeDBInstanceAttribute
- Asset Type ID: ALIBABA_CLOUD_RDS_INSTANCE
- Action: DescribeDBInstanceAttribute

**Alibaba Cloud**
- RIT Name: alibaba-cloud-rds-instance
- Service: rds
- Permission Required: rds:DescribeDBInstanceEncryptionKey
- Asset Type ID: ALIBABA_CLOUD_RDS_INSTANCE
- Action: DescribeDBInstanceEncryptionKey

**Alibaba Cloud**
- RIT Name: alibaba-cloud-rds-instance
- Service: rds
- Permission Required: rds:DescribeDBInstanceIPArrayList
- Asset Type ID: ALIBABA_CLOUD_RDS_INSTANCE
- Action: DescribeDBInstanceIPArrayList

**Alibaba Cloud**
- RIT Name: alibaba-cloud-rds-instance
- Service: rds
- Permission Required: rds:DescribeDBInstances
- Asset Type ID: ALIBABA_CLOUD_RDS_INSTANCE
- Action: DescribeDBInstances

**Alibaba Cloud**
- RIT Name: alibaba-cloud-rds-instance
- Service: rds
- Permission Required: rds:DescribeDBInstanceSSL
- Asset Type ID: ALIBABA_CLOUD_RDS_INSTANCE
- Action: DescribeDBInstanceSSL

**Alibaba Cloud**
- RIT Name: alibaba-cloud-rds-instance
- Service: rds
- Permission Required: rds:DescribeDBInstanceTDE
- Asset Type ID: ALIBABA_CLOUD_RDS_INSTANCE
- Action: DescribeDBInstanceTDE

**Alibaba Cloud**
- RIT Name: alibaba-cloud-rds-instance
- Service: rds
- Permission Required: rds:DescribeParameters
- Asset Type ID: ALIBABA_CLOUD_RDS_INSTANCE
- Action: DescribeParameters

**Alibaba Cloud**
- RIT Name: alibaba-cloud-rds-instance
- Service: rds
- Permission Required: rds:DescribeTags
- Asset Type ID: ALIBABA_CLOUD_RDS_INSTANCE
- Action: DescribeTags

**AWS**
- RIT Name: aws-elastic-transcoder-pipelines
- Service: elastictranscoder
- Permission Required: elastictranscoder:ListPipelines
- Asset Type ID: AWS_ELASTIC_TRANSCODER_PIPELINE
- Action: ListPipelines

**Azure**
- RIT Name: azure-devops-pipelines
- Service: Microsoft.DevOps
- Permission Required: Microsoft.DevOps/pipelines/read
- Asset Type ID: AZURE_DEV_OPS_PIPELINES
- Action: ListBySubscription

**Azure**
- RIT Name: azure-orbital-spacecrafts
- Service: Microsoft.Orbital
- Permission Required: Microsoft.Orbital/Spacecrafts
- Asset Type ID: AZURE_ORBITAL_SPACECRAFT
- Action: ListBySubscription

**Azure**
- RIT Name: azure-orbital-spacecrafts
- Service: Microsoft.Orbital
- Permission Required: Microsoft.Orbital/spacecrafts/read
- Asset Type ID: AZURE_ORBITAL_SPACECRAFT
- Action: ListBySubscription
