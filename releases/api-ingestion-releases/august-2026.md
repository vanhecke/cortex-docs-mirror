# August 2026
Applies to: CLOUD CLOUD-RT CLOUD-PM XSIAM
src: api-ingestion-releases/august-2026

## New API Ingestions

These are the Cortex Cloud API ingestions introduced in the August 2026 release. For the complete list of API ingestions see the [Cortex Cloud Discovery Catalog](../../platform/readme~k8s.md).

| Cloud Service Provider | RIT Name | Service | Permission Required | Asset Type ID | Action |
|---|---|---|---|---|---|
| Alibaba Cloud | alibaba-cloud-ack-cluster | cs | cs:GetClusters | ALIBABA\_CLOUD\_ACK\_CLUSTER | DescribeClustersV1 |
| Alibaba Cloud | alibaba-cloud-eiam-instance | eiam | eiam:ListInstances | ALIBABA\_CLOUD\_EIAM\_INSTANCE | ListInstances |
| Alibaba Cloud | alibaba-cloud-eiam-instance | eiam | eiam:GetPasswordComplexityConfiguration | ALIBABA\_CLOUD\_EIAM\_INSTANCE | GetPasswordComplexityConfiguration |
| Alibaba Cloud | alibaba-cloud-eiam-instance | eiam | eiam:GetPasswordExpirationConfiguration | ALIBABA\_CLOUD\_EIAM\_INSTANCE | GetPasswordExpirationConfiguration |
| Alibaba Cloud | alibaba-cloud-eiam-instance | eiam | eiam:GetInstanceControlConfiguration | ALIBABA\_CLOUD\_EIAM\_INSTANCE | GetInstanceControlConfiguration |
| Alibaba Cloud | alibaba-cloud-eiam-user | eiam | eiam:ListUsers | ALIBABA\_CLOUD\_EIAM\_USER | ListUsers |
| Alibaba Cloud | alibaba-cloud-eiam-user | eiam | eiam:GetUser | ALIBABA\_CLOUD\_EIAM\_USER | GetUser |
| AWS | aws-app-stream-app-block-builder | appstream | appstream:DescribeAppBlockBuilders | AWS\_APP\_STREAM\_APP\_BLOCK\_BUILDER | DescribeAppBlockBuilders |
| AWS | aws-app-stream-app-block-builder | appstream | appstream:ListTagsForResource | AWS\_APP\_STREAM\_APP\_BLOCK\_BUILDER | ListTagsForResource |
| AWS | aws-cognito-identity-provider | cognito-idp | cognito-idp:ListIdentityProviders | AWS\_COGNITO\_USER\_POOL\_IDENTITY\_PROVIDER | ListIdentityProviders |
| AWS | aws-cognito-identity-provider | cognito-idp | cognito-idp:DescribeIdentityProvider | AWS\_COGNITO\_USER\_POOL\_IDENTITY\_PROVIDER | DescribeIdentityProvider |
| AWS | aws-dms-data-provider | dms | dms:ListDataProviders | AWS\_DMS\_DATA\_PROVIDER | ListDataProviders |
| AWS | aws-dms-data-provider | dms | dms:ListTagsForResource | AWS\_DMS\_DATA\_PROVIDER | ListTagsForResource |
| AWS | aws-dms-instance-profile | dms | dms:ListInstanceProfiles | AWS\_DMS\_INSTANCE\_PROFILE | ListInstanceProfiles |
| AWS | aws-dms-instance-profile | dms | dms:ListTagsForResource | AWS\_DMS\_INSTANCE\_PROFILE | ListTagsForResource |
| AWS | aws-dms-replication-config | dms | dms:DescribeReplicationConfigs | AWS\_DMS\_REPLICATION\_CONFIG | DescribeReplicationConfigs |
| AWS | aws-dms-replication-config | dms | dms:ListTagsForResource | AWS\_DMS\_REPLICATION\_CONFIG | ListTagsForResource |
| AWS | aws-dms-replication-subnet-group | dms | dms:DescribeReplicationSubnetGroups | AWS\_DMS\_REPLICATION\_SUBNET\_GROUP | DescribeReplicationSubnetGroups |
| AWS | aws-dms-replication-subnet-group | dms | dms:ListTagsForResource | AWS\_DMS\_REPLICATION\_SUBNET\_GROUP | ListTagsForResource |
| AWS | aws-neptune-analytics-graph | neptune-graph | neptune-graph:ListGraphs | AWS\_NEPTUNE\_ANALYTICS\_GRAPH | ListGraphs |
| AWS | aws-neptune-analytics-graph | neptune-graph | neptune-graph:GetGraph | AWS\_NEPTUNE\_ANALYTICS\_GRAPH | GetGraph |
| AWS | aws-neptune-analytics-graph | neptune-graph | neptune-graph:ListTagsForResource | AWS\_NEPTUNE\_ANALYTICS\_GRAPH | ListTagsForResource |
| AWS | aws-route53-domains-operation | route53domains | route53domains:ListOperations | AWS\_ROUTE53\_DOMAINS\_OPERATION | ListOperations |
| AWS | aws-route53-profile | route53profiles | route53profiles:ListProfiles | AWS\_ROUTE53\_PROFILE | ListProfiles |
| AWS | aws-route53-profile | route53profiles | route53profiles:GetProfile | AWS\_ROUTE53\_PROFILE | GetProfile |
| AWS | aws-route53-profile | route53profiles | route53profiles:ListTagsForResource | AWS\_ROUTE53\_PROFILE | ListTagsForResource |
| AWS | aws-servicequotas-service-quota | servicequotas | servicequotas:ListServiceQuotas | AWS\_SERVICE\_QUOTA\_VPC | ListServiceQuotas |
| AWS | aws-servicequotas-service-quota | servicequotas | servicequotas:ListTagsForResource | AWS\_SERVICE\_QUOTA\_VPC | ListTagsForResource |
| Azure | azure-active-directory-authentication-flows-policy | Microsoft.Graph | Policy.Read.All | AZURE\_ACTIVE\_DIRECTORY\_AUTHENTICATION\_FLOWS\_POLICY | GetAuthenticationFlowsPolicy |
| Azure | azure-active-directory-authentication-flows-policy | Microsoft.Graph | Policy.ReadWrite.AuthenticationFlows | AZURE\_ACTIVE\_DIRECTORY\_AUTHENTICATION\_FLOWS\_POLICY | GetAuthenticationFlowsPolicy |
| Azure | azure-app-container-apps-job | Microsoft.App | Microsoft.App/jobs/read | AZURE\_APP\_CONTAINER\_APPS\_JOB | ListBySubscription |
| Azure | azure-app-container-apps-revision-replicas | Microsoft.App | Microsoft.App/containerApps/revisions/replicas/read | AZURE\_APP\_CONTAINER\_APP\_REVISION\_REPLICAS | ListReplicas |
| Azure | azure-app-container-apps-revisions | Microsoft.App | Microsoft.App/containerApps/revisions/read | AZURE\_APP\_CONTAINER\_APP\_REVISION | ListRevisions |
| Azure | azure-azurestack-registrations | Microsoft.AzureStack | Microsoft.AzureStack/registrations/read | AZURE\_STACK\_HUB | ListBySubscription |
| Azure | azure-entra-password-policy | Microsoft.Graph | Domain.Read.All | ENTRAID\_PASSWORD\_POLICY | domain.ListDomain |
| Azure | azure-monitor-private-link-scope | Microsoft.Insights | Microsoft.Insights/PrivateLinkScopes/ScopedResources/Read | AZURE\_MONITOR\_PRIVATE\_LINK\_SCOPE | List |
| Azure | azure-monitor-private-link-scope | Microsoft.Insights | Microsoft.Insights/PrivateLinkScopes/Read | AZURE\_MONITOR\_PRIVATE\_LINK\_SCOPE | List |
| Azure | azure-mysql-flexible-server-configurations | Microsoft.DBforMySQL | Microsoft.DBforMySQL/flexibleServers/read | AZURE\_MY\_SQL\_FLEXIBLE\_SERVER\_CONFIGURATION | ListByServer |
| Azure | azure-mysql-flexible-server-configurations | Microsoft.DBforMySQL | Microsoft.DBforMySQL/flexibleServers/configurations/read | AZURE\_MY\_SQL\_FLEXIBLE\_SERVER\_CONFIGURATION | ListByServer |
| Azure | azure-powerbi-dedicated-capacities-diagnostic-settings | Microsoft.PowerBIdedicated | Microsoft.PowerBIDedicated/capacities/read | AZURE\_POWER\_BI\_DEDICATED\_CAPACITIES\_DIAGNOSTIC\_SETTINGS | List |
| Azure | azure-powerbi-dedicated-capacities-diagnostic-settings | Microsoft.PowerBIdedicated | Microsoft.Insights/DiagnosticSettings/Read | AZURE\_POWER\_BI\_DEDICATED\_CAPACITIES\_DIAGNOSTIC\_SETTINGS | List |
| Azure | azure-role-eligibility-schedule | Microsoft.Authorization | Microsoft.Authorization/roleEligibilitySchedules/Get | AZURE\_ROLE\_ELIGIBILITY\_SCHEDULE | ListForScope |
| GCP | gcloud-gke-backup-backup-plan | gkebackup | gkebackup.backupPlans.list | GCLOUD\_GKE\_BACKUP\_BACKUP\_PLAN | gkebackup.projects.locations.backupPlans.list |
| GCP | gcloud-gke-backup-backup-plan | gkebackup | gkebackup.backupPlans.getIamPolicy | GCLOUD\_GKE\_BACKUP\_BACKUP\_PLAN | gkebackup.projects.locations.backupPlans.getIamPolicy |
| GCP | gcloud-secretsmanager-regional-secret | secretmanager | secretmanager.secrets.list | GOOGLE\_REGIONAL\_SECRETS\_MANAGER | secretmanager.projects.locations.secrets.list |

## Updated API Ingestions

These are the Cortex Cloud API ingestions introduced in the August 2026 release. For the complete list of API ingestions see the [Cortex Cloud Discovery Catalog](../../platform/readme~k8s.md).

| Cloud Service Provider | RIT Name | Service | Permission Required | Asset Type ID | Action |
|---|---|---|---|---|---|
| AWS | aws-cognito-user-pool | cognito-idp | cognito-idp:ListUserPools | AMAZON\_COGNITO\_USER\_POOL | ListUserPools |
| AWS | aws-cognito-user-pool | cognito-idp | cognito-idp:DescribeUserPool | AMAZON\_COGNITO\_USER\_POOL | DescribeUserPool |
| AWS | aws-cognito-user-pool | cognito-idp | cognito-idp:ListTagsForResource | AMAZON\_COGNITO\_USER\_POOL | ListTagsForResource |
| AWS | aws-route53-list-hosted-zones | route53 | route53:ListHostedZones | ROUTE53\_HOSTED\_ZONE | ListHostedZones |
| AWS | aws-route53-list-hosted-zones | route53 | route53:ListResourceRecordSets | ROUTE53\_HOSTED\_ZONE | ListResourceRecordSets |
| AWS | aws-route53-list-hosted-zones | route53 | route53:GetDNSSEC | ROUTE53\_HOSTED\_ZONE | GetDNSSEC |
| AWS | aws-route53resolver-resolver-endpoint | route53resolver | route53resolver:ListTagsForResource | AWS\_ROUTE53RESOLVER\_RESOLVER\_ENDPOINT | ListTagsForResource |
| AWS | aws-route53resolver-resolver-endpoint | route53resolver | route53resolver:ListResolverEndpoints | AWS\_ROUTE53RESOLVER\_RESOLVER\_ENDPOINT | ListResolverEndpoints |
| Azure | azure-active-directory-conditional-access-policy | Microsoft.Graph | Policy.Read.All | AZURE\_ACTIVE\_DIRECTORY\_CONDITIONAL\_ACCESS\_POLICY | conditionalAccess.ListPolicies |
| Azure | azure-active-directory-user | Microsoft.Graph | User.Read.All | AZURE\_ACTIVE\_DIRECTORY\_USER | user.ListUser |
| Azure | azure-app-service-web-apps-functions | Microsoft.Web | Microsoft.Web/sites/Read | AZURE\_APP\_SERVICE\_WEB\_APPS\_FUNCTIONS | ListFunctions |
| Azure | azure-app-service-web-apps-functions | Microsoft.Web | microsoft.web/sites/functions/read | AZURE\_APP\_SERVICE\_WEB\_APPS\_FUNCTIONS | ListFunctions |
| GCP | gcloud-compute-instances-ssh-key | compute | compute.instances.list | GCP\_SSH\_KEY\_PAIR | compute.instances.list |
| OCI | oci-iam-user | identity | USER\_INSPECT | OCI\_IAM\_USER | ListDomains, ListUsers |
