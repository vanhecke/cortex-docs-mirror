# November 2026
Applies to: CLOUD CLOUD-RT CLOUD-PM XSIAM
src: api-ingestion-releases/november-2026

## New API Ingestions

These are the Cortex Cloud API ingestions introduced in the November 2026 release. For the complete list of API ingestions see the [Cortex Cloud Discovery Catalog](../../platform/readme~k8s.md).

| Cloud Service Provider | RIT Name | Service | Permission Required | Asset Type ID | Action |
|---|---|---|---|---|---|
| Alibaba Cloud | alibaba-cloud-cbn-transit-router | cbn | cen:ListTransitRouters | ALIBABA\_CLOUD\_CBN\_TRANSIT\_ROUTER | ListTransitRouters |
| Alibaba Cloud | alibaba-cloud-cbn-transit-router-route-table | cbn | cen:ListTransitRouterRouteEntries | ALIBABA\_CLOUD\_CBN\_TRANSIT\_ROUTER\_ROUTE\_TABLE | ListTransitRouterRouteEntries |
| Alibaba Cloud | alibaba-cloud-cbn-transit-router-route-table | cbn | cen:ListTransitRouterRouteTables | ALIBABA\_CLOUD\_CBN\_TRANSIT\_ROUTER\_ROUTE\_TABLE | ListTransitRouterRouteTables |
| Alibaba Cloud | alibaba-cloud-cloudsso-access-assignment | cloudsso | cloudsso:ListAccessAssignments | ALIBABA\_CLOUD\_CLOUDSSO\_ACCESS\_ASSIGNMENT | ListAccessAssignments |
| Alibaba Cloud | alibaba-cloud-cloudsso-directory | cloudsso | cloudsso:GetDirectoryStatistics | ALIBABA\_CLOUD\_CLOUDSSO\_DIRECTORY | GetDirectoryStatistics |
| Alibaba Cloud | alibaba-cloud-cloudsso-directory | cloudsso | cloudsso:GetMFAAuthenticationSettingInfo | ALIBABA\_CLOUD\_CLOUDSSO\_DIRECTORY | GetMFAAuthenticationSettingInfo |
| Alibaba Cloud | alibaba-cloud-cloudsso-directory | cloudsso | cloudsso:GetPasswordPolicy | ALIBABA\_CLOUD\_CLOUDSSO\_DIRECTORY | GetPasswordPolicy |
| Alibaba Cloud | alibaba-cloud-cloudsso-directory | cloudsso | cloudsso:ListAccessConfigurations | ALIBABA\_CLOUD\_CLOUDSSO\_DIRECTORY | ListAccessConfigurations |
| Alibaba Cloud | alibaba-cloud-cloudsso-directory | cloudsso | cloudsso:ListDirectories | ALIBABA\_CLOUD\_CLOUDSSO\_DIRECTORY | ListDirectories |
| Alibaba Cloud | alibaba-cloud-cloudsso-directory | cloudsso | cloudsso:ListSCIMServerCredentials | ALIBABA\_CLOUD\_CLOUDSSO\_DIRECTORY | ListSCIMServerCredentials |
| Alibaba Cloud | alibaba-cloud-hologram-instance | hologram | hologram:ListInstances | ALIBABA\_CLOUD\_HOLOGRAM\_INSTANCE | ListInstances |
| AWS | aws-apigateway-base-path-mapping | apigateway | apigateway:GET | AMAZON\_API\_GATEWAY\_BASE\_PATH\_MAPPING | GetBasePathMappings |
| AWS | aws-apigateway-base-path-mapping | apigateway | apigateway:GET | AMAZON\_API\_GATEWAY\_BASE\_PATH\_MAPPING | GetDomainNames |
| AWS | aws-appflow-connector | appflow | appflow:ListConnectors | AMAZON\_APPFLOW\_CONNECTOR | ListConnectors |
| AWS | aws-bedrock-agentcore-agent-runtime-version | bedrock-agentcore | bedrock-agentcore:GetAgentRuntime | AWS\_BEDROCK\_AGENTCORE\_AGENT\_RUNTIME\_VERSION | GetAgentRuntime |
| AWS | aws-bedrock-agentcore-agent-runtime-version | bedrock-agentcore | bedrock-agentcore:GetResourcePolicy | AWS\_BEDROCK\_AGENTCORE\_AGENT\_RUNTIME\_VERSION | GetResourcePolicy |
| AWS | aws-bedrock-agentcore-agent-runtime-version | bedrock-agentcore | bedrock-agentcore:ListAgentRuntimes | AWS\_BEDROCK\_AGENTCORE\_AGENT\_RUNTIME\_VERSION | ListAgentRuntimes |
| AWS | aws-bedrock-agentcore-agent-runtime-version | bedrock-agentcore | bedrock-agentcore:ListAgentRuntimeVersions | AWS\_BEDROCK\_AGENTCORE\_AGENT\_RUNTIME\_VERSION | ListAgentRuntimeVersions |
| AWS | aws-bedrock-agentcore-agent-runtime-version | bedrock-agentcore | bedrock-agentcore:ListTagsForResource | AWS\_BEDROCK\_AGENTCORE\_AGENT\_RUNTIME\_VERSION | ListTagsForResource |
| AWS | aws-bedrock-agentcore-code-interpreter | bedrock-agentcore | bedrock-agentcore:GetCodeInterpreter | AWS\_BEDROCK\_AGENTCORE\_CODE\_INTERPRETER | GetCodeInterpreter |
| AWS | aws-bedrock-agentcore-code-interpreter | bedrock-agentcore | bedrock-agentcore:ListCodeInterpreters | AWS\_BEDROCK\_AGENTCORE\_CODE\_INTERPRETER | ListCodeInterpreters |
| AWS | aws-bedrock-agentcore-code-interpreter | bedrock-agentcore | bedrock-agentcore:ListTagsForResource | AWS\_BEDROCK\_AGENTCORE\_CODE\_INTERPRETER | ListTagsForResource |
| AWS | aws-bedrock-agentcore-gateway-target | bedrock-agentcore | bedrock-agentcore:GetGatewayTarget | AWS\_BEDROCK\_AGENTCORE\_GATEWAY\_TARGET | GetGatewayTarget |
| AWS | aws-bedrock-agentcore-gateway-target | bedrock-agentcore | bedrock-agentcore:ListGateways | AWS\_BEDROCK\_AGENTCORE\_GATEWAY\_TARGET | ListGateways |
| AWS | aws-bedrock-agentcore-gateway-target | bedrock-agentcore | bedrock-agentcore:ListGatewayTargets | AWS\_BEDROCK\_AGENTCORE\_GATEWAY\_TARGET | ListGatewayTargets |
| AWS | aws-bedrock-agentcore-gateway-target | bedrock-agentcore | bedrock-agentcore:ListTagsForResource | AWS\_BEDROCK\_AGENTCORE\_GATEWAY\_TARGET | ListTagsForResource |
| AWS | aws-bedrock-agentcore-harness | bedrock-agentcore | bedrock-agentcore:GetHarness | AWS\_BEDROCK\_AGENTCORE\_HARNESS | GetHarness |
| AWS | aws-bedrock-agentcore-harness | bedrock-agentcore | bedrock-agentcore:ListHarnesses | AWS\_BEDROCK\_AGENTCORE\_HARNESS | ListHarnesses |
| AWS | aws-bedrock-agentcore-harness | bedrock-agentcore | bedrock-agentcore:ListTagsForResource | AWS\_BEDROCK\_AGENTCORE\_HARNESS | ListTagsForResource |
| AWS | aws-bedrock-flow | bedrock-agent | bedrock:GetFlow | AWS\_BEDROCK\_FLOW | GetFlow |
| AWS | aws-bedrock-flow | bedrock-agent | bedrock:ListFlows | AWS\_BEDROCK\_FLOW | ListFlows |
| AWS | aws-bedrock-flow | bedrock-agent | bedrock:ListTagsForResource | AWS\_BEDROCK\_FLOW | ListTagsForResource |
| AWS | aws-bedrock-flow-alias | bedrock-agent | bedrock:GetFlowAlias | AWS\_BEDROCK\_FLOW\_ALIAS | GetFlowAlias |
| AWS | aws-bedrock-flow-alias | bedrock-agent | bedrock:ListFlowAliases | AWS\_BEDROCK\_FLOW\_ALIAS | ListFlowAliases |
| AWS | aws-bedrock-flow-alias | bedrock-agent | bedrock:ListFlows | AWS\_BEDROCK\_FLOW\_ALIAS | ListFlows (via aws-bedrock-flow) |
| AWS | aws-bedrock-flow-alias | bedrock-agent | bedrock:ListTagsForResource | AWS\_BEDROCK\_FLOW\_ALIAS | ListTagsForResource |
| AWS | aws-bedrock-guardrail | bedrock | bedrock:GetGuardrail | AWS\_BEDROCK\_GUARDRAIL | GetGuardrail |
| AWS | aws-bedrock-guardrail | bedrock | bedrock:ListGuardrails | AWS\_BEDROCK\_GUARDRAIL | ListGuardrails |
| AWS | aws-bedrock-guardrail | bedrock | bedrock:ListTagsForResource | AWS\_BEDROCK\_GUARDRAIL | ListTagsForResource |
| AWS | aws-cloudwatch-logs-delivery | logs | logs:DescribeDeliveries | AWS\_CLOUDWATCH\_LOGS\_DELIVERY | DescribeDeliveries |
| AWS | aws-cloudwatch-logs-delivery | logs | logs:GetDelivery | AWS\_CLOUDWATCH\_LOGS\_DELIVERY | GetDelivery |
| AWS | aws-cloudwatch-logs-delivery | logs | logs:ListTagsForResource | AWS\_CLOUDWATCH\_LOGS\_DELIVERY | ListTagsForResource |
| AWS | aws-codeconnections-host | codeconnections | codeconnections:ListHosts | AWS\_CODECONNECTIONS\_HOST | ListHosts |
| AWS | aws-codeconnections-host | codeconnections | codeconnections:ListTagsForResource | AWS\_CODECONNECTIONS\_HOST | ListTagsForResource |
| AWS | aws-connect-contact-flow | connect | connect:DescribeContactFlow | AWS\_CONNECT\_CONTACT\_FLOW | DescribeContactFlow |
| AWS | aws-connect-contact-flow | connect | connect:ListContactFlows | AWS\_CONNECT\_CONTACT\_FLOW | ListContactFlows |
| AWS | aws-connect-contact-flow | connect | connect:ListInstances | AWS\_CONNECT\_CONTACT\_FLOW | ListInstances |
| AWS | aws-connect-security-profile-applications | connect | connect:ListInstances | AWS\_CONNECT\_SECURITY\_PROFILE\_APPLICATIONS | ListInstances |
| AWS | aws-connect-security-profile-applications | connect | connect:ListSecurityProfileApplications | AWS\_CONNECT\_SECURITY\_PROFILE\_APPLICATIONS | ListSecurityProfileApplications |
| AWS | aws-connect-security-profile-applications | connect | connect:ListSecurityProfiles | AWS\_CONNECT\_SECURITY\_PROFILE\_APPLICATIONS | ListSecurityProfiles |
| AWS | aws-dms-data-migration | dms | dms:DescribeDataMigrations | AWS\_DMS\_DATA\_MIGRATION | DescribeDataMigrations |
| AWS | aws-dms-data-migration | dms | dms:ListTagsForResource | AWS\_DMS\_DATA\_MIGRATION | ListTagsForResource |
| AWS | aws-ec2-image-builder-lifecycle-policy | imagebuilder | imagebuilder:GetLifecyclePolicy | AWS\_EC2\_IMAGE\_BUILDER\_LIFECYCLE\_POLICY | GetLifecyclePolicy |
| AWS | aws-ec2-image-builder-lifecycle-policy | imagebuilder | imagebuilder:ListLifecyclePolicies | AWS\_EC2\_IMAGE\_BUILDER\_LIFECYCLE\_POLICY | ListLifecyclePolicies |
| AWS | aws-pinpoint-app | mobiletargeting | mobiletargeting:GetApps | AWS\_PINPOINT\_APP | GetApps |
| AWS | aws-qconnect-assistant | wisdom | wisdom:ListAssistants | AWS\_QCONNECT\_ASSISTANT | ListAssistants |
| AWS | aws-route53resolver-dnssec-config | route53resolver | route53resolver:ListResolverDnssecConfigs | AWS\_ROUTE53RESOLVER\_DNSSEC\_CONFIG | ListResolverDnssecConfigs |
| AWS | aws-sagemaker-mlflow-tracking-server | sagemaker | sagemaker:DescribeMlflowTrackingServer | AWS\_SAGEMAKER\_MLFLOW\_TRACKING\_SERVER | DescribeMlflowTrackingServer |
| AWS | aws-sagemaker-mlflow-tracking-server | sagemaker | sagemaker:ListMlflowTrackingServers | AWS\_SAGEMAKER\_MLFLOW\_TRACKING\_SERVER | ListMlflowTrackingServers |
| AWS | aws-sagemaker-mlflow-tracking-server | sagemaker | sagemaker:ListTags | AWS\_SAGEMAKER\_MLFLOW\_TRACKING\_SERVER | ListTags |
| AWS | aws-ssm-ops-item-related-item | ssm | ssm:DescribeOpsItems | AWS\_SSM\_OPS\_ITEM\_RELATED\_ITEM | DescribeOpsItems |
| AWS | aws-ssm-ops-item-related-item | ssm | ssm:ListOpsItemRelatedItems | AWS\_SSM\_OPS\_ITEM\_RELATED\_ITEM | ListOpsItemRelatedItems |
| AWS | aws-ssm-ops-metadata | ssm | ssm:ListOpsMetadata | AWS\_SSM\_OPS\_METADATA | ListOpsMetadata |
| AWS | aws-ssm-ops-metadata | ssm | ssm:ListTagsForResource | AWS\_SSM\_OPS\_METADATA | ListTagsForResource |
| AWS | aws-ssm-quicksetup-configuration | ssm-quicksetup | ssm-quicksetup:ListConfigurations | AWS\_SSM\_QUICKSETUP\_CONFIGURATION | ListConfigurations |
| AWS | aws-ssm-quicksetup-configuration | ssm-quicksetup | ssm-quicksetup:ListTagsForResource | AWS\_SSM\_QUICKSETUP\_CONFIGURATION | ListTagsForResource |
| Azure | azure-data-protection-backup-vault-diagnostic-settings | Microsoft.DataProtection | Microsoft.DataProtection/backupVaults/read | AZURE\_DATA\_PROTECTION\_BACKUP\_VAULT\_DIAGNOSTIC\_SETTINGS | GetInSubscription |
| Azure | azure-data-protection-backup-vault-diagnostic-settings | Microsoft.Insights | Microsoft.Insights/DiagnosticSettings/Read | AZURE\_DATA\_PROTECTION\_BACKUP\_VAULT\_DIAGNOSTIC\_SETTINGS | List |
| Azure | azure-key-vault-secret | Microsoft.KeyVault | Microsoft.KeyVault/vaults/secrets/getSecret/action | AZURE\_KEY\_VAULT\_SECRET | GET |
| Azure | azure-key-vault-secret | Microsoft.KeyVault | Microsoft.KeyVault/vaults/secrets/readMetadata/action | AZURE\_KEY\_VAULT\_SECRET | GET |
| Azure | azure-network-security-perimeter | Microsoft.Network | Microsoft.Network/networkSecurityPerimeters/read | AZURE\_NETWORK\_SECURITY\_PERIMETER | ListBySubscription |
| Azure | azure-sql-db-short-term-retention-policies | Microsoft.Sql | Microsoft.Sql/servers/databases/backupShortTermRetentionPolicies/read | AZURE\_SQL\_DB\_SHORT\_TERM\_RETENTION\_POLICIES | ListByDatabase |
| Azure | azure-sql-db-short-term-retention-policies | Microsoft.Sql | Microsoft.Sql/servers/databases/read | AZURE\_SQL\_DB\_SHORT\_TERM\_RETENTION\_POLICIES | ListByServer |
| Azure | azure-sql-db-short-term-retention-policies | Microsoft.Sql | Microsoft.Sql/servers/read | AZURE\_SQL\_DB\_SHORT\_TERM\_RETENTION\_POLICIES | List |
| GCP | gcloud-bigquery-model | bigqueryv2 | bigquery.datasets.list | GCLOUD\_BIGQUERY\_MODEL | bigquery.datasets.list |
| GCP | gcloud-bigquery-model | bigqueryv2 | bigquery.models.list | GCLOUD\_BIGQUERY\_MODEL | bigquery.models.list |
| GCP | gcloud-dataplex-datascan | dataplexv1 | dataplex.datascans.get | GCLOUD\_DATAPLEX\_DATASCAN | dataplex.projects.locations.dataScans.get |
| GCP | gcloud-dataplex-datascan | dataplex | dataplex.datascans.getData | GCLOUD\_DATAPLEX\_DATASCAN | dataplex.projects.locations.dataScans.get (view=FULL) |
| GCP | gcloud-dataplex-datascan | dataplexv1 | dataplex.datascans.list | GCLOUD\_DATAPLEX\_DATASCAN | dataplex.projects.locations.dataScans.list |
| GCP | gcloud-dialogflow-cx-agent-tool | dialogflowv3 | dialogflow.tools.list | GCLOUD\_DIALOGFLOW\_CX\_AGENT\_TOOL | dialogflow.projects.locations.agents.tools.list |
| GCP | gcp-gemini-agent-platform-agent-credential | agentidentity | agentidentity.authProviders.list | GCP\_GEMINI\_AGENT\_PLATFORM\_AGENT\_CREDENTIAL | agentidentity.projects.locations.authProviders.list |
| GCP | gcp-gemini-agent-platform-agent-credential | agentregistry | agentregistry.bindings.list | GCP\_GEMINI\_AGENT\_PLATFORM\_AGENT\_CREDENTIAL | agentregistry.projects.locations.bindings.list |
| GCP | gcp-gemini-agent-platform-agent-gateway | networkservices | networkservices.agentGateways.list | GCP\_GEMINI\_AGENT\_PLATFORM\_AGENT\_GATEWAY | networkservices.projects.locations.agentGateways.list |
| GCP | gcp-gemini-agent-platform-agent-identity | agentregistry | agentregistry.agents.list | GCP\_GEMINI\_AGENT\_PLATFORM\_AGENT\_IDENTITY | agentregistry.projects.locations.agents.list |
| GCP | gcp-gemini-agent-platform-agent-registry | agentregistry | agentregistry.services.list | GCP\_GEMINI\_AGENT\_PLATFORM\_AGENT\_REGISTRY | agentregistry.projects.locations.services.list |
| GCP | gcp-gemini-agent-platform-iam-agent-communication-policy | agentregistry | agentregistry.mcpServers.list | GCP\_GEMINI\_AGENT\_PLATFORM\_IAM\_AGENT\_COMMUNICATION\_POLICY | agentregistry.projects.locations.mcpServers.list (via gcp-gemini-agent-platform-mcp-server) |
| GCP | gcp-gemini-agent-platform-iam-agent-communication-policy | iap | iap.webServices.getIamPolicy | GCP\_GEMINI\_AGENT\_PLATFORM\_IAM\_AGENT\_COMMUNICATION\_POLICY | iap.getIamPolicy |
| GCP | gcp-gemini-agent-platform-managed-agent | aiplatform | aiplatform.agents.list | GCP\_GEMINI\_AGENT\_PLATFORM\_MANAGED\_AGENT | aiplatform.projects.locations.agents.list |
| GCP | gcp-gemini-agent-platform-mcp-server | agentregistry | agentregistry.mcpServers.list | GCP\_GEMINI\_AGENT\_PLATFORM\_MCP\_SERVER | agentregistry.projects.locations.mcpServers.list |
| GCP | gcp-gemini-agent-platform-reasoning-engine-runtime-revision | aiplatform | aiplatform.reasoningEngineRuntimeRevisions.list | GCP\_GEMINI\_AGENT\_PLATFORM\_REASONING\_ENGINE\_RUNTIME\_REVISION | aiplatform.projects.locations.reasoningEngines.runtimeRevisions.list |
| GCP | gcp-gemini-agent-platform-reasoning-engine-runtime-revision | aiplatform | aiplatform.reasoningEngines.list | GCP\_GEMINI\_AGENT\_PLATFORM\_REASONING\_ENGINE\_RUNTIME\_REVISION | aiplatform.projects.locations.reasoningEngines.list (via gcloud-vertex-ai-aiplatform-reasoning-engine) |
| GCP | gcp-gemini-agent-platform-skill | aiplatform | aiplatform.skills.list | GCP\_GEMINI\_AGENT\_PLATFORM\_AGENT\_SKILL | aiplatform.projects.locations.skills.list |
| IBM Cloud | ibm-activity-tracker-route | atracker | atracker.route.list | IBM\_ACTIVITY\_TRACKER\_ROUTE | list |
| IBM Cloud | ibm-activity-tracker-route | global-search-tagging | global-search-tagging.resource.read | IBM\_ACTIVITY\_TRACKER\_ROUTE | v2 (via ibm-resource-tags) |
| IBM Cloud | ibm-activity-tracker-setting | atracker | atracker.setting.get | IBM\_ACTIVITY\_TRACKER\_SETTING | get |
| IBM Cloud | ibm-activity-tracker-target | atracker | atracker.target.list | IBM\_ACTIVITY\_TRACKER\_TARGET | list |
| IBM Cloud | ibm-activity-tracker-target | global-search-tagging | global-search-tagging.resource.read | IBM\_ACTIVITY\_TRACKER\_TARGET | v2 (via ibm-resource-tags) |
| IBM Cloud | ibm-container-registry-image | container-registry | container-registry.image.list | IBM\_CONTAINER\_REGISTRY\_IMAGE | list |
| IBM Cloud | ibm-event-streams-instance | global-search-tagging | global-search-tagging.resource.read | IBM\_EVENT\_STREAMS\_INSTANCE | v2 (via ibm-resource-tags) |
| IBM Cloud | ibm-event-streams-instance | resource-controller | resource-controller.instance.retrieve | IBM\_EVENT\_STREAMS\_INSTANCE | retrieve |
| IBM Cloud | ibm-iam-access-group | iam-access-groups | iam-groups.groups.list | IBM\_IAM\_ACCESS\_GROUP | list |
| IBM Cloud | ibm-iam-access-group-member | iam-access-groups | iam-groups.groups.list | IBM\_IAM\_ACCESS\_GROUP\_MEMBER | list |
| IBM Cloud | ibm-iam-access-group-member | iam-access-groups | iam-groups.members.list | IBM\_IAM\_ACCESS\_GROUP\_MEMBER | list |
| IBM Cloud | ibm-iam-identity-account-setting | iam-identity-token-api | iam-identity.account.get | IBM\_IAM\_ACCOUNT | getAccountSettings |
| IBM Cloud | ibm-iam-policy | iam-policy-management | iam.policy.read | IBM\_IAM\_POLICY | list |
| IBM Cloud | ibm-iam-role | iam-policy-management | iam.policy.read | IBM\_IAM\_ROLE | list |
| IBM Cloud | ibm-iam-service-id | iam-identity-token-api | iam-identity.serviceid.list | IBM\_IAM\_SERVICE\_ID | list |
| IBM Cloud | ibm-iam-trusted-profile | iam-identity-token-api | iam-identity.profile.get | IBM\_IAM\_TRUSTED\_PROFILE | list |
| IBM Cloud | ibm-iam-user | user-management | user-management.user-setting.retrieve | IBM\_IAM\_USER | get |
| IBM Cloud | ibm-iam-user | user-management | user-management.user.retrieve | IBM\_IAM\_USER | list |
| IBM Cloud | ibm-key-protect-instance-policy | key-protect | kms.instancepolicies.read | IBM\_KEY\_PROTECT\_INSTANCE\_POLICY | getInstancePolicy |
| IBM Cloud | ibm-key-protect-key | key-protect | kms.policies.read | IBM\_KEY\_PROTECT\_KEY | getPolicy |
| IBM Cloud | ibm-key-protect-key | key-protect | kms.secrets.list | IBM\_KEY\_PROTECT\_KEY | getKeys |
| IBM Cloud | ibm-key-protect-registration | key-protect | kms.registrations.list | IBM\_KEY\_PROTECT\_REGISTRATION | getRegistrationsAllKeys |
| IBM Cloud | ibm-kubernetes-cluster | kubernetes-containers-v1-v2 | containers-kubernetes.cluster.read | IBM\_KUBERNETES\_CLUSTER | vpc\_get\_clusters |
| IBM Cloud | ibm-kubernetes-worker | kubernetes-containers-v1-v2 | containers-kubernetes.cluster.read | IBM\_KUBERNETES\_WORKER | vpc\_get\_workers |
| IBM Cloud | ibm-mysql-deployment-info | cloud-databases-api-cloud-databases-api-v5 | GET /v5/:platform/deployments/:deployment\_id | IBM\_MYSQL\_DEPLOYMENT | getDeploymentInfo |
| IBM Cloud | ibm-mysql-deployment-info | cloud-databases-api-cloud-databases-api-v5 | GET /v5/ibm/deployments/:deployment\_id/allowlists/ip\_addresses | IBM\_MYSQL\_DEPLOYMENT | getAllowlist |
| IBM Cloud | ibm-object-storage-bucket | cloud-object-storage | cloud-object-storage.account.get\_account\_buckets | IBM\_CLOUD\_OBJECT\_STORAGE\_BUCKET | ListBuckets |
| IBM Cloud | ibm-object-storage-bucket | cloud-object-storage | cloud-object-storage.bucket.get\_cors | IBM\_CLOUD\_OBJECT\_STORAGE\_BUCKET | GetBucketCors |
| IBM Cloud | ibm-object-storage-bucket | cloud-object-storage | cloud-object-storage.bucket.get\_lifecycle | IBM\_CLOUD\_OBJECT\_STORAGE\_BUCKET | GetBucketLifecycleConfiguration |
| IBM Cloud | ibm-postgresql-deployment-info | cloud-databases-api-cloud-databases-api-v5 | GET /v5/:platform/deployments/:deployment\_id | IBM\_POSTGRESQL\_DEPLOYMENT | getDeploymentInfo |
| IBM Cloud | ibm-postgresql-deployment-info | cloud-databases-api-cloud-databases-api-v5 | GET /v5/ibm/deployments/:deployment\_id/allowlists/ip\_addresses | IBM\_POSTGRESQL\_DEPLOYMENT | getAllowlist |
| IBM Cloud | ibm-resource-instances | resource-controller | resource-controller.instance.retrieve | — | list |
| IBM Cloud | ibm-resource-tags | search | global-search-tagging.resource.read | — | v2 |
| IBM Cloud | ibm-secret-manager-secret | secrets-manager-secrets-manager-v2 | secrets-manager.secret-policies.get | IBM\_SECRETS\_MANAGER\_SECRET | — |
| IBM Cloud | ibm-secret-manager-secret | secrets-manager-secrets-manager-v2 | secrets-manager.secrets.list | IBM\_SECRETS\_MANAGER\_SECRET | list |
| IBM Cloud | ibm-secret-manager-secret-group | secrets-manager-secrets-manager-v2 | secrets-manager.secret-groups.list | IBM\_SECRETS\_MANAGER\_SECRET\_GROUP | list |
| IBM Cloud | ibm-vpc | vpc | is.vpc.vpc.list | IBM\_NETWORKING\_VPC | list |
| IBM Cloud | ibm-vpc | vpc | is.vpc.vpc.read | IBM\_NETWORKING\_VPC | — |
| IBM Cloud | ibm-vpc-block-storage-snapshot | vpc | is.snapshot.snapshot.list | IBM\_BLOCK\_STORAGE\_SNAPSHOT | list |
| IBM Cloud | ibm-vpc-block-storage-snapshot | vpc | is.snapshot.snapshot.read | IBM\_BLOCK\_STORAGE\_SNAPSHOT | — |
| IBM Cloud | ibm-vpc-block-storage-volume | vpc | is.volume.volume.read | IBM\_BLOCK\_STORAGE\_VOLUME | list |
| IBM Cloud | ibm-vpc-flow-log-collector | vpc | is.flow-log-collector.flow-log-collector.read | IBM\_FLOW\_LOG\_COLLECTOR | list |
| IBM Cloud | ibm-vpc-loadbalancer | vpc | is.load-balancer.load-balancer.view | IBM\_LOAD\_BALANCER\_VPC\_LOAD\_BALANCER | list |
| IBM Cloud | ibm-vpc-network-acl | vpc | is.network-acl.network-acl.list | IBM\_NETWORKING\_NETWORK\_ACL | list |
| IBM Cloud | ibm-vpc-network-acl | vpc | is.network-acl.network-acl.read | IBM\_NETWORKING\_NETWORK\_ACL | — |
| IBM Cloud | ibm-vpc-network-public-gateway | vpc | is.public-gateway.public-gateway.list | IBM\_NETWORKING\_PUBLIC\_GATEWAY | list |
| IBM Cloud | ibm-vpc-network-public-gateway | vpc | is.public-gateway.public-gateway.read | IBM\_NETWORKING\_PUBLIC\_GATEWAY | — |
| IBM Cloud | ibm-vpc-network-security-group | vpc | is.security-group.security-group.list | IBM\_NETWORKING\_SECURITY\_GROUP | list |
| IBM Cloud | ibm-vpc-network-security-group | vpc | is.security-group.security-group.read | IBM\_NETWORKING\_SECURITY\_GROUP | — |
| IBM Cloud | ibm-vpc-network-subnet | vpc | is.subnet.subnet.list | IBM\_NETWORKING\_SUBNET | list |
| IBM Cloud | ibm-vpc-network-subnet | vpc | is.subnet.subnet.read | IBM\_NETWORKING\_SUBNET | — |
| IBM Cloud | ibm-vpc-network-vpn-gateway | vpc | is.vpn.vpn.list | IBM\_NETWORKING\_VPN\_GATEWAY | list |
| IBM Cloud | ibm-vpc-network-vpn-ike-policy | vpc | is.vpn.vpn.list | IBM\_NETWORKING\_VPN\_IKE\_POLICY | list |
| IBM Cloud | ibm-vpc-network-vpn-ipsec-policy | vpc | is.vpn.vpn.list | IBM\_NETWORKING\_VPN\_IPSEC\_POLICY | list |
| IBM Cloud | ibm-vpc-virtual-server-image | vpc | is.image.image.list | IBM\_VIRTUAL\_SERVER\_VPC\_IMAGE | list |
| IBM Cloud | ibm-vpc-virtual-server-image | vpc | is.image.image.read | IBM\_VIRTUAL\_SERVER\_VPC\_IMAGE | — |
| IBM Cloud | ibm-vpc-virtual-server-instance | vpc | is.instance.instance.list | IBM\_VIRTUAL\_SERVER\_VPC\_INSTANCE | list |
| IBM Cloud | ibm-vpc-virtual-server-instance | vpc | is.instance.instance.read | IBM\_VIRTUAL\_SERVER\_VPC\_INSTANCE | — |
| IBM Cloud | ibm-vpc-virtual-server-instance-group | vpc | is.instance-group.instance-group.list | IBM\_VIRTUAL\_SERVER\_VPC\_INSTANCE\_GROUP | list |
| IBM Cloud | ibm-vpc-virtual-server-instance-group | vpc | is.instance-group.instance-group.read | IBM\_VIRTUAL\_SERVER\_VPC\_INSTANCE\_GROUP | — |
| OCI | oci-iam-api-key | identity-domains | DOMAIN\_APIKEY\_READ | OCI\_IAM\_API\_KEY | ListApiKeys |
| OCI | oci-iam-api-key | identity-domains | USER\_INSPECT | OCI\_IAM\_API\_KEY | ListUsers |

## Updated API Ingestions

These are the Cortex Cloud API ingestions updated in the November 2026 release. For the complete list of API ingestions see the [Cortex Cloud Discovery Catalog](../../platform/readme~k8s.md).

| Cloud Service Provider | RIT Name | Service | Permission Required | Asset Type ID | Action |
|---|---|---|---|---|---|
| Alibaba Cloud | alibaba-cloud-kms-key | kms | kms:DescribeKey | ALIBABA\_CLOUD\_KMS\_KEY | DescribeKey |
| Alibaba Cloud | alibaba-cloud-kms-key | kms | kms:DescribeSecret | ALIBABA\_CLOUD\_KMS\_KEY | DescribeSecret |
| Alibaba Cloud | alibaba-cloud-kms-key | kms | kms:GetKeyPolicy | ALIBABA\_CLOUD\_KMS\_KEY | GetKeyPolicy |
| Alibaba Cloud | alibaba-cloud-kms-key | kms | kms:ListAliasesByKeyId | ALIBABA\_CLOUD\_KMS\_KEY | ListAliasesByKeyId |
| Alibaba Cloud | alibaba-cloud-kms-key | kms | kms:ListKeys | ALIBABA\_CLOUD\_KMS\_KEY | ListKeys |
| Alibaba Cloud | alibaba-cloud-kms-key | kms | kms:ListKeyVersions | ALIBABA\_CLOUD\_KMS\_KEY | ListKeyVersions |
| Alibaba Cloud | alibaba-cloud-kms-key | kms | kms:ListResourceTags | ALIBABA\_CLOUD\_KMS\_KEY | ListResourceTags |
| AWS | aws-app-stream-app-block-builder | appstream | appstream:DescribeAppBlockBuilders | AWS\_APP\_STREAM\_APP\_BLOCK\_BUILDER | DescribeAppBlockBuilders |
| AWS | aws-app-stream-app-block-builder | appstream | appstream:ListTagsForResource | AWS\_APP\_STREAM\_APP\_BLOCK\_BUILDER | ListTagsForResource |
| AWS | aws-bedrock-agentcore-agent-runtime | bedrock-agentcore | bedrock-agentcore:GetAgentRuntime | AWS\_BEDROCK\_AGENTCORE\_AGENT\_RUNTIME | GetAgentRuntime |
| AWS | aws-bedrock-agentcore-agent-runtime | bedrock-agentcore | bedrock-agentcore:GetResourcePolicy | AWS\_BEDROCK\_AGENTCORE\_AGENT\_RUNTIME | GetResourcePolicy |
| AWS | aws-bedrock-agentcore-agent-runtime | bedrock-agentcore | bedrock-agentcore:ListAgentRuntimes | AWS\_BEDROCK\_AGENTCORE\_AGENT\_RUNTIME | ListAgentRuntimes |
| AWS | aws-bedrock-agentcore-agent-runtime | bedrock-agentcore | bedrock-agentcore:ListTagsForResource | AWS\_BEDROCK\_AGENTCORE\_AGENT\_RUNTIME | ListTagsForResource |
| AWS | aws-bedrock-agentcore-agent-runtime-endpoint | bedrock-agentcore | bedrock-agentcore:GetAgentRuntimeEndpoint | AWS\_BEDROCK\_AGENTCORE\_AGENT\_RUNTIME\_ENDPOINT | GetAgentRuntimeEndpoint |
| AWS | aws-bedrock-agentcore-agent-runtime-endpoint | bedrock-agentcore | bedrock-agentcore:GetResourcePolicy | AWS\_BEDROCK\_AGENTCORE\_AGENT\_RUNTIME\_ENDPOINT | GetResourcePolicy |
| AWS | aws-bedrock-agentcore-agent-runtime-endpoint | bedrock-agentcore | bedrock-agentcore:ListAgentRuntimeEndpoints | AWS\_BEDROCK\_AGENTCORE\_AGENT\_RUNTIME\_ENDPOINT | ListAgentRuntimeEndpoints |
| AWS | aws-bedrock-agentcore-agent-runtime-endpoint | bedrock-agentcore | bedrock-agentcore:ListAgentRuntimes | AWS\_BEDROCK\_AGENTCORE\_AGENT\_RUNTIME\_ENDPOINT | ListAgentRuntimes |
| AWS | aws-bedrock-agentcore-agent-runtime-endpoint | bedrock-agentcore | bedrock-agentcore:ListTagsForResource | AWS\_BEDROCK\_AGENTCORE\_AGENT\_RUNTIME\_ENDPOINT | ListTagsForResource |
| AWS | aws-bedrock-agentcore-gateway | bedrock-agentcore | bedrock-agentcore:GetGateway | AWS\_BEDROCK\_AGENTCORE\_GATEWAY | GetGateway |
| AWS | aws-bedrock-agentcore-gateway | bedrock-agentcore | bedrock-agentcore:GetResourcePolicy | AWS\_BEDROCK\_AGENTCORE\_GATEWAY | GetResourcePolicy |
| AWS | aws-bedrock-agentcore-gateway | bedrock-agentcore | bedrock-agentcore:ListGateways | AWS\_BEDROCK\_AGENTCORE\_GATEWAY | ListGateways |
| AWS | aws-bedrock-agentcore-gateway | bedrock-agentcore | bedrock-agentcore:ListTagsForResource | AWS\_BEDROCK\_AGENTCORE\_GATEWAY | ListTagsForResource |
| AWS | aws-cloudwatch-log-group | logs | logs:DescribeLogGroups | CLOUDWATCH\_LOG\_GROUP | DescribeLogGroups |
| AWS | aws-cloudwatch-log-group | logs | logs:DescribeSubscriptionFilters | CLOUDWATCH\_LOG\_GROUP | DescribeSubscriptionFilters |
| AWS | aws-cloudwatch-log-group | logs | logs:GetDataProtectionPolicy | CLOUDWATCH\_LOG\_GROUP | GetDataProtectionPolicy |
| AWS | aws-cloudwatch-log-group | logs | logs:ListTagsForResource | CLOUDWATCH\_LOG\_GROUP | ListTagsForResource |
| AWS | aws-describe-ssl-policies | elasticloadbalancing | elasticloadbalancing:DescribeSSLPolicies | AWS\_ELB\_SSL\_POLICY | DescribeSSLPolicies |
| AWS | aws-dynamodb-describe-table | dynamodb | dynamodb:DescribeContinuousBackups | AMAZON\_DYNAMODB\_TABLE | DescribeContinuousBackups |
| AWS | aws-dynamodb-describe-table | dynamodb | dynamodb:DescribeTable | AMAZON\_DYNAMODB\_TABLE | DescribeTable |
| AWS | aws-dynamodb-describe-table | dynamodb | dynamodb:GetResourcePolicy | AMAZON\_DYNAMODB\_TABLE | GetResourcePolicy |
| AWS | aws-dynamodb-describe-table | dynamodb | dynamodb:ListTables | AMAZON\_DYNAMODB\_TABLE | ListTables |
| AWS | aws-dynamodb-describe-table | dynamodb | dynamodb:ListTagsOfResource | AMAZON\_DYNAMODB\_TABLE | ListTagsOfResource |
| AWS | aws-ecr-registry | ecr | ecr:DescribePullThroughCacheRules | CONTAINER\_REGISTRY | DescribePullThroughCacheRules |
| AWS | aws-ecr-registry | ecr | ecr:DescribeRegistry | CONTAINER\_REGISTRY | DescribeRegistry |
| AWS | aws-ecr-registry | ecr | ecr:GetRegistryPolicy | CONTAINER\_REGISTRY | GetRegistryPolicy |
| AWS | aws-eks-describe-cluster | eks | eks:DescribeCluster | EKS\_CLUSTER | DescribeCluster |
| AWS | aws-eks-describe-cluster | eks | eks:ListClusters | EKS\_CLUSTER | ListClusters |
| AWS | aws-eks-describe-cluster | eks | eks:ListFargateProfiles | EKS\_CLUSTER | ListFargateProfiles |
| AWS | aws-eks-describe-cluster | eks | eks:ListTagsForResource | EKS\_CLUSTER | — |
| AWS | aws-elbv2-describe-load-balancers | elasticloadbalancingv2 | elasticloadbalancing:DescribeListenerAttributes | AWS\_LOAD\_BALANCER | DescribeListenerAttributes |
| AWS | aws-elbv2-describe-load-balancers | elasticloadbalancingv2 | elasticloadbalancing:DescribeListeners | AWS\_LOAD\_BALANCER | DescribeListeners |
| AWS | aws-elbv2-describe-load-balancers | elasticloadbalancingv2 | elasticloadbalancing:DescribeLoadBalancerAttributes | AWS\_LOAD\_BALANCER | DescribeLoadBalancerAttributes |
| AWS | aws-elbv2-describe-load-balancers | elasticloadbalancingv2 | elasticloadbalancing:DescribeLoadBalancers | AWS\_LOAD\_BALANCER | DescribeLoadBalancers |
| AWS | aws-elbv2-describe-load-balancers | elasticloadbalancingv2 | elasticloadbalancing:DescribeRules | AWS\_LOAD\_BALANCER | DescribeRules |
| AWS | aws-elbv2-describe-load-balancers | elasticloadbalancingv2 | elasticloadbalancing:DescribeTags | AWS\_LOAD\_BALANCER | DescribeTags |
| AWS | aws-elbv2-describe-load-balancers | elasticloadbalancingv2 | elasticloadbalancing:DescribeTargetGroups | AWS\_LOAD\_BALANCER | DescribeTargetGroups |
| AWS | aws-elbv2-describe-load-balancers | elasticloadbalancingv2 | elasticloadbalancing:DescribeTargetHealth | AWS\_LOAD\_BALANCER | DescribeTargetHealth |
| AWS | aws-event-bridge-global-endpoint | events | events:ListEndpoints | AWS\_EVENT\_BRIDGE\_GLOBAL\_ENDPOINT | ListEndpoints |
| AWS | aws-lambda-list-functions | lambda | lambda:GetFunctionRecursionConfig | LAMBDA\_FUNCTION | GetFunctionRecursionConfig |
| AWS | aws-lambda-list-functions | lambda | lambda:GetFunctionUrlConfig | LAMBDA\_FUNCTION | GetFunctionUrlConfig |
| AWS | aws-lambda-list-functions | lambda | lambda:GetPolicy | LAMBDA\_FUNCTION | GetPolicy |
| AWS | aws-lambda-list-functions | lambda | lambda:ListFunctions | LAMBDA\_FUNCTION | ListFunctions |
| AWS | aws-lambda-list-functions | lambda | lambda:ListTags | LAMBDA\_FUNCTION | ListTags |
| AWS | aws-memorydb-parameter-group | memorydb | memorydb:DescribeParameterGroups | AWS\_MEMORYDB\_PARAMETER\_GROUP | DescribeParameterGroups |
| AWS | aws-memorydb-parameter-group | memorydb | memorydb:DescribeParameters | AWS\_MEMORYDB\_PARAMETER\_GROUP | DescribeParameters |
| AWS | aws-memorydb-parameter-group | memorydb | memorydb:ListTags | AWS\_MEMORYDB\_PARAMETER\_GROUP | ListTags |
| AWS | aws-opensearch-serverless-collection | aoss | aoss:BatchGetCollection | AWS\_OPENSEARCH\_SERVERLESS\_COLLECTION | BatchGetCollection |
| AWS | aws-opensearch-serverless-collection | aoss | aoss:ListCollections | AWS\_OPENSEARCH\_SERVERLESS\_COLLECTION | ListCollections |
| AWS | aws-opensearch-serverless-collection | aoss | aoss:ListTagsForResource | AWS\_OPENSEARCH\_SERVERLESS\_COLLECTION | ListTagsForResource |
| AWS | aws-s3api-get-bucket-acl | cloudformation | cloudformation:GetResource | S3\_BUCKET | GetResource |
| AWS | aws-s3api-get-bucket-acl | s3 | s3:GetAccelerateConfiguration | S3\_BUCKET | GetBucketAccelerateConfiguration |
| AWS | aws-s3api-get-bucket-acl | s3control | s3:GetAccountPublicAccessBlock | S3\_BUCKET | GetPublicAccessBlock |
| AWS | aws-s3api-get-bucket-acl | s3 | s3:GetAnalyticsConfiguration | S3\_BUCKET | ListBucketAnalyticsConfigurations |
| AWS | aws-s3api-get-bucket-acl | s3 | s3:GetBucketAcl | S3\_BUCKET | GetBucketAcl |
| AWS | aws-s3api-get-bucket-acl | s3 | s3:GetBucketCORS | S3\_BUCKET | GetBucketCors |
| AWS | aws-s3api-get-bucket-acl | s3 | s3:GetBucketLocation | S3\_BUCKET | GetBucketLocation |
| AWS | aws-s3api-get-bucket-acl | s3 | s3:GetBucketLogging | S3\_BUCKET | GetBucketLogging |
| AWS | aws-s3api-get-bucket-acl | s3 | s3:GetBucketNotification | S3\_BUCKET | GetBucketNotificationConfiguration |
| AWS | aws-s3api-get-bucket-acl | s3 | s3:GetBucketObjectLockConfiguration | S3\_BUCKET | GetObjectLockConfiguration |
| AWS | aws-s3api-get-bucket-acl | s3 | s3:GetBucketOwnershipControls | S3\_BUCKET | GetBucketOwnershipControls |
| AWS | aws-s3api-get-bucket-acl | s3 | s3:GetBucketPolicy | S3\_BUCKET | GetBucketPolicy |
| AWS | aws-s3api-get-bucket-acl | s3 | s3:GetBucketPolicyStatus | S3\_BUCKET | GetBucketPolicyStatus |
| AWS | aws-s3api-get-bucket-acl | s3 | s3:GetBucketPublicAccessBlock | S3\_BUCKET | GetPublicAccessBlock |
| AWS | aws-s3api-get-bucket-acl | s3 | s3:GetBucketTagging | S3\_BUCKET | GetBucketTagging |
| AWS | aws-s3api-get-bucket-acl | s3 | s3:GetBucketVersioning | S3\_BUCKET | GetBucketVersioning |
| AWS | aws-s3api-get-bucket-acl | s3 | s3:GetBucketWebsite | S3\_BUCKET | GetBucketWebsite |
| AWS | aws-s3api-get-bucket-acl | s3 | s3:GetEncryptionConfiguration | S3\_BUCKET | GetBucketEncryption |
| AWS | aws-s3api-get-bucket-acl | s3 | s3:GetLifecycleConfiguration | S3\_BUCKET | GetBucketLifecycleConfiguration |
| AWS | aws-s3api-get-bucket-acl | s3 | s3:ListBuckets | S3\_BUCKET | ListBuckets |
| AWS | aws-sagemaker-app-image-config | sagemaker | sagemaker:ListAppImageConfigs | AMAZON\_SAGEMAKER\_APP\_IMAGE\_CONFIG | ListAppImageConfigs |
| AWS | aws-sagemaker-app-image-config | sagemaker | sagemaker:ListTags | AMAZON\_SAGEMAKER\_APP\_IMAGE\_CONFIG | ListTags |
| AWS | aws-sqs-get-queue-attributes | sqs | sqs:GetQueueAttributes | SQS\_QUEUE\_ATTRIBUTES | GetQueueAttributes |
| AWS | aws-sqs-get-queue-attributes | sqs | sqs:ListQueues | SQS\_QUEUE\_ATTRIBUTES | ListQueues |
| AWS | eai-aws-cloudwatch-log-group | logs | logs:DescribeLogGroups | CLOUDWATCH\_LOG\_GROUP | DescribeLogGroups |
| AWS | eai-aws-cloudwatch-log-group | logs | logs:DescribeSubscriptionFilters | CLOUDWATCH\_LOG\_GROUP | DescribeSubscriptionFilters |
| AWS | eai-aws-cloudwatch-log-group | logs | logs:GetDataProtectionPolicy | CLOUDWATCH\_LOG\_GROUP | GetDataProtectionPolicy |
| AWS | eai-aws-cloudwatch-log-group | logs | logs:ListTagsForResource | CLOUDWATCH\_LOG\_GROUP | ListTagsForResource |
| AWS | eai-aws-dynamodb-describe-table | dynamodb | dynamodb:DescribeContinuousBackups | AMAZON\_DYNAMODB\_TABLE | DescribeContinuousBackups |
| AWS | eai-aws-dynamodb-describe-table | dynamodb | dynamodb:DescribeTable | AMAZON\_DYNAMODB\_TABLE | DescribeTable |
| AWS | eai-aws-dynamodb-describe-table | dynamodb | dynamodb:GetResourcePolicy | AMAZON\_DYNAMODB\_TABLE | GetResourcePolicy |
| AWS | eai-aws-dynamodb-describe-table | dynamodb | dynamodb:ListTables | AMAZON\_DYNAMODB\_TABLE | — |
| AWS | eai-aws-dynamodb-describe-table | dynamodb | dynamodb:ListTagsOfResource | AMAZON\_DYNAMODB\_TABLE | ListTagsOfResource |
| AWS | eai-aws-eks-describe-cluster | eks | eks:DescribeCluster | EKS\_CLUSTER | DescribeCluster |
| AWS | eai-aws-eks-describe-cluster | eks | eks:ListClusters | EKS\_CLUSTER | — |
| AWS | eai-aws-eks-describe-cluster | eks | eks:ListFargateProfiles | EKS\_CLUSTER | ListFargateProfiles |
| AWS | eai-aws-eks-describe-cluster | eks | eks:ListTagsForResource | EKS\_CLUSTER | — |
| AWS | eai-aws-elbv2-describe-load-balancers | elasticloadbalancingv2 | elasticloadbalancing:DescribeListenerAttributes | AWS\_LOAD\_BALANCER | DescribeListenerAttributes |
| AWS | eai-aws-elbv2-describe-load-balancers | elasticloadbalancingv2 | elasticloadbalancing:DescribeListeners | AWS\_LOAD\_BALANCER | DescribeListeners |
| AWS | eai-aws-elbv2-describe-load-balancers | elasticloadbalancingv2 | elasticloadbalancing:DescribeLoadBalancerAttributes | AWS\_LOAD\_BALANCER | DescribeLoadBalancerAttributes |
| AWS | eai-aws-elbv2-describe-load-balancers | elasticloadbalancingv2 | elasticloadbalancing:DescribeLoadBalancers | AWS\_LOAD\_BALANCER | DescribeLoadBalancers |
| AWS | eai-aws-elbv2-describe-load-balancers | elasticloadbalancingv2 | elasticloadbalancing:DescribeRules | AWS\_LOAD\_BALANCER | DescribeRules |
| AWS | eai-aws-elbv2-describe-load-balancers | elasticloadbalancingv2 | elasticloadbalancing:DescribeTags | AWS\_LOAD\_BALANCER | DescribeTags |
| AWS | eai-aws-elbv2-describe-load-balancers | elasticloadbalancingv2 | elasticloadbalancing:DescribeTargetGroups | AWS\_LOAD\_BALANCER | DescribeTargetGroups |
| AWS | eai-aws-elbv2-describe-load-balancers | elasticloadbalancingv2 | elasticloadbalancing:DescribeTargetHealth | AWS\_LOAD\_BALANCER | DescribeTargetHealth |
| AWS | eai-aws-lambda-list-functions | lambda | lambda:GetFunction | LAMBDA\_FUNCTION | GetFunction |
| AWS | eai-aws-lambda-list-functions | lambda | lambda:GetFunctionRecursionConfig | LAMBDA\_FUNCTION | GetFunctionRecursionConfig |
| AWS | eai-aws-lambda-list-functions | lambda | lambda:GetFunctionUrlConfig | LAMBDA\_FUNCTION | GetFunctionUrlConfig |
| AWS | eai-aws-lambda-list-functions | lambda | lambda:GetPolicy | LAMBDA\_FUNCTION | GetPolicy |
| AWS | eai-aws-lambda-list-functions | lambda | lambda:ListTags | LAMBDA\_FUNCTION | ListTags |
| AWS | eai-aws-opensearch-serverless-collection | aoss | aoss:BatchGetCollection | AWS\_OPENSEARCH\_SERVERLESS\_COLLECTION | BatchGetCollection |
| AWS | eai-aws-opensearch-serverless-collection | aoss | aoss:ListTagsForResource | AWS\_OPENSEARCH\_SERVERLESS\_COLLECTION | ListTagsForResource |
| AWS | eai-aws-route53-list-hosted-zones | route53 | route53:GetDNSSEC | ROUTE53\_HOSTED\_ZONE | GetDNSSEC |
| AWS | eai-aws-route53-list-hosted-zones | route53 | route53:GetHostedZone | ROUTE53\_HOSTED\_ZONE | GetHostedZone |
| AWS | eai-aws-route53-list-hosted-zones | route53 | route53:ListResourceRecordSets | ROUTE53\_HOSTED\_ZONE | ListResourceRecordSets |
| AWS | eai-aws-route53-list-hosted-zones | route53 | route53:ListTagsForResource | ROUTE53\_HOSTED\_ZONE | ListTagsForResource |
| AWS | eai-aws-s3api-get-bucket-acl | cloudcontrolapi | cloudformation:GetResource | S3\_BUCKET | GetResource |
| AWS | eai-aws-s3api-get-bucket-acl | s3 | s3:GetAccelerateConfiguration | S3\_BUCKET | GetBucketAccelerateConfiguration |
| AWS | eai-aws-s3api-get-bucket-acl | s3control | s3:GetAccountPublicAccessBlock | S3\_BUCKET | GetPublicAccessBlock |
| AWS | eai-aws-s3api-get-bucket-acl | s3 | s3:GetAnalyticsConfiguration | S3\_BUCKET | ListBucketAnalyticsConfigurations |
| AWS | eai-aws-s3api-get-bucket-acl | s3 | s3:GetBucketAcl | S3\_BUCKET | GetBucketAcl |
| AWS | eai-aws-s3api-get-bucket-acl | s3 | s3:GetBucketCORS | S3\_BUCKET | GetBucketCors |
| AWS | eai-aws-s3api-get-bucket-acl | s3 | s3:GetBucketLocation | S3\_BUCKET | GetBucketLocation |
| AWS | eai-aws-s3api-get-bucket-acl | s3 | s3:GetBucketLogging | S3\_BUCKET | GetBucketLogging |
| AWS | eai-aws-s3api-get-bucket-acl | s3 | s3:GetBucketNotification | S3\_BUCKET | GetBucketNotificationConfiguration |
| AWS | eai-aws-s3api-get-bucket-acl | s3 | s3:GetBucketObjectLockConfiguration | S3\_BUCKET | GetObjectLockConfiguration |
| AWS | eai-aws-s3api-get-bucket-acl | s3 | s3:GetBucketOwnershipControls | S3\_BUCKET | GetBucketOwnershipControls |
| AWS | eai-aws-s3api-get-bucket-acl | s3 | s3:GetBucketPolicy | S3\_BUCKET | GetBucketPolicy |
| AWS | eai-aws-s3api-get-bucket-acl | s3 | s3:GetBucketPolicyStatus | S3\_BUCKET | GetBucketPolicyStatus |
| AWS | eai-aws-s3api-get-bucket-acl | s3 | s3:GetBucketPublicAccessBlock | S3\_BUCKET | GetPublicAccessBlock |
| AWS | eai-aws-s3api-get-bucket-acl | s3 | s3:GetBucketTagging | S3\_BUCKET | GetBucketTagging |
| AWS | eai-aws-s3api-get-bucket-acl | s3 | s3:GetBucketVersioning | S3\_BUCKET | GetBucketVersioning |
| AWS | eai-aws-s3api-get-bucket-acl | s3 | s3:GetBucketWebsite | S3\_BUCKET | GetBucketWebsite |
| AWS | eai-aws-s3api-get-bucket-acl | s3 | s3:GetEncryptionConfiguration | S3\_BUCKET | GetBucketEncryption |
| AWS | eai-aws-s3api-get-bucket-acl | s3 | s3:GetLifecycleConfiguration | S3\_BUCKET | GetBucketLifecycleConfiguration |
| AWS | eai-aws-s3api-get-bucket-acl | s3 | s3:ListBuckets | S3\_BUCKET | ListBuckets |
| Azure | azure-active-directory-service-principal-app | Microsoft.Graph | Application.Read.All | ACTIVE\_DIRECTORY\_SERVICE\_PRINCIPAL\_APP | servicePrincipal.ListServicePrincipal |
| Azure | azure-active-directory-service-principal-app | Microsoft.Graph | Directory.Read.All | ACTIVE\_DIRECTORY\_SERVICE\_PRINCIPAL\_APP | ListAppRoleAssignments |
| Azure | azure-active-directory-service-principal-app | Microsoft.Graph | Directory.Read.All | ACTIVE\_DIRECTORY\_SERVICE\_PRINCIPAL\_APP | ListMemberOf |
| Azure | azure-active-directory-user | Microsoft.Graph | Directory.Read.All | AZURE\_ACTIVE\_DIRECTORY\_USER | ListMemberOf |
| Azure | azure-active-directory-user | Microsoft.Graph | User.Read.All | AZURE\_ACTIVE\_DIRECTORY\_USER | user.ListUser |
| Azure | azure-app-service | Microsoft.Web | Microsoft.Web/Provider/GetWebAppStacks | AZURE\_APP\_SERVICE | GetWebAppStacks |
| Azure | azure-app-service | Microsoft.Web | Microsoft.Web/WebApps/GetAuthSettings | AZURE\_APP\_SERVICE | GetAuthSettings |
| Azure | azure-app-service | Microsoft.Web | Microsoft.Web/WebApps/GetBackupConfiguration | AZURE\_APP\_SERVICE | GetBackupConfiguration |
| Azure | azure-app-service | Microsoft.Web | Microsoft.Web/WebApps/GetConfiguration | AZURE\_APP\_SERVICE | GetConfiguration |
| Azure | azure-app-service | Microsoft.Web | Microsoft.Web/WebApps/read | AZURE\_APP\_SERVICE | List |
| Azure | azure-cache-redis | Microsoft.Cache | Microsoft.Cache/redis | AZURE\_REDIS\_CACHE | ListBySubscription |
| Azure | azure-event-grid-domain-event-subscription | Microsoft.EventGrid | Microsoft.EventGrid/domains/eventSubscriptions/read | AZURE\_EVENT\_GRID\_DOMAIN\_EVENT\_SUBSCRIPTION | ListByDomain |
| Azure | azure-event-grid-domain-event-subscription | Microsoft.EventGrid | Microsoft.EventGrid/domains/read | AZURE\_EVENT\_GRID\_DOMAIN\_EVENT\_SUBSCRIPTION | ListBySubscription |
| Azure | azure-event-grid-topic-event-subscription | Microsoft.EventGrid | Microsoft.EventGrid/topics/eventSubscriptions/read | AZURE\_EVENT\_GRID\_TOPIC\_EVENT\_SUBSCRIPTION | ListByTopic |
| Azure | azure-event-grid-topic-event-subscription | Microsoft.EventGrid | Microsoft.EventGrid/topics/read | AZURE\_EVENT\_GRID\_TOPIC\_EVENT\_SUBSCRIPTION | ListBySubscription |
| Azure | azure-kubernetes-cluster | Microsoft.ContainerService | Microsoft.ContainerService/managedClusters/read | AZURE\_KUBERNETES\_CLUSTER | List |
| Azure | azure-monitor-log-profiles-list | Microsoft.Insights | Microsoft.Insights/diagnosticSettings | AZURE\_LOG\_PROFILE | List |
| Azure | azure-monitor-log-profiles-list | Microsoft.Insights | Microsoft.Insights/logprofiles | AZURE\_LOG\_PROFILE | List |
| Azure | azure-monitor-log-profiles-list | Microsoft.Resources | Microsoft.Resources/subscriptions/locations/read | AZURE\_LOG\_PROFILE | ListLocations |
| Azure | azure-network-nsg-list | Microsoft.Network | Microsoft.Network/networkSecurityGroups | AZURE\_SECURITY\_GROUP | ListAll |
| Azure | azure-network-subnet-list | Microsoft.Network | Microsoft.Network/virtualNetworks | AZURE\_SUBNET | ListAll |
| Azure | azure-network-vnet-list | Microsoft.Network | Microsoft.Network/virtualNetworks | AZURE\_VIRTUAL\_NETWORK | List |
| Azure | azure-network-vnet-list | Microsoft.Resources | Microsoft.Resources/Resources/read | AZURE\_VIRTUAL\_NETWORK | ListAll |
| Azure | azure-postgresql-flexible-server | Microsoft.DBforPostgreSQL | Microsoft.DBforPostgreSQL/flexibleServers/configurations/read | AZURE\_POSTGRE\_SQL\_FLEXIBLE\_SERVER | Get |
| Azure | azure-postgresql-flexible-server | Microsoft.DBforPostgreSQL | Microsoft.DBforPostgreSQL/flexibleServers/firewallRules/read | AZURE\_POSTGRE\_SQL\_FLEXIBLE\_SERVER | Get |
| Azure | azure-postgresql-flexible-server | Microsoft.DBforPostgreSQL | Microsoft.DBforPostgreSQL/flexibleServers/read | AZURE\_POSTGRE\_SQL\_FLEXIBLE\_SERVER | List |
| Azure | azure-powerbi-dedicated-capacities-diagnostic-settings | Microsoft.Insights | Microsoft.Insights/DiagnosticSettings/Read | AZURE\_POWER\_BI\_DEDICATED\_CAPACITIES\_DIAGNOSTIC\_SETTINGS | List |
| Azure | azure-powerbi-dedicated-capacities-diagnostic-settings | Microsoft.PowerBIDedicated | Microsoft.PowerBIDedicated/capacities/read | AZURE\_POWER\_BI\_DEDICATED\_CAPACITIES\_DIAGNOSTIC\_SETTINGS | List |
| Azure | azure-recovery-service-vault | Microsoft.RecoveryServices | Microsoft.RecoveryServices/Vaults/read | AZURE\_RECOVERY\_SERVICE\_VAULT | Get |
| Azure | azure-recovery-service-vault | Microsoft.RecoveryServices | Microsoft.RecoveryServices/Vaults/read | AZURE\_RECOVERY\_SERVICE\_VAULT | ListBySubscriptionId |
| Azure | azure-sql-db-list | Microsoft.Sql | Microsoft.Sql/servers | AZURE\_SQL\_DATABASE | List |
| Azure | azure-sql-server-list | Microsoft.Sql | Microsoft.Sql/servers | AZURE\_SQL\_SERVER | List |
| Azure | azure\_active\_directory\_group | Microsoft.Graph | Directory.Read.All | AZURE\_ACTIVE\_DIRECTORY\_GROUP | ListMemberOf |
| Azure | azure\_active\_directory\_group | Microsoft.Graph | Directory.Read.All | AZURE\_ACTIVE\_DIRECTORY\_GROUP | ListMembers |
| Azure | azure\_active\_directory\_group | Microsoft.Graph | GroupMember.Read.All | AZURE\_ACTIVE\_DIRECTORY\_GROUP | group.ListGroup |
| GCP | eai-gcloud-bigtable-instance-list | bigtableadmin | bigtableadmin.instances.get | GOOGLE\_CLOUD\_BIGTABLE\_INSTANCE | bigtableadmin.projects.instances.get |
| GCP | eai-gcloud-bigtable-instance-list | bigtableadmin | bigtableadmin.instances.getIamPolicy | GOOGLE\_CLOUD\_BIGTABLE\_INSTANCE | bigtableadmin.projects.instances.getIamPolicy |
| GCP | eai-gcloud-compute-instances-list | compute | compute.disks.get | GOOGLE\_COMPUTE\_ENGINE\_VM\_INSTANCE | compute.disks.get |
| GCP | eai-gcloud-compute-instances-list | compute | compute.instances.get | GOOGLE\_COMPUTE\_ENGINE\_VM\_INSTANCE | compute.instances.get |
| GCP | eai-gcloud-compute-instances-list | compute | compute.instances.getEffectiveFirewalls | GOOGLE\_COMPUTE\_ENGINE\_VM\_INSTANCE | compute.instances.getEffectiveFirewalls |
| GCP | eai-gcloud-compute-instances-list | compute | compute.instances.getIamPolicy | GOOGLE\_COMPUTE\_ENGINE\_VM\_INSTANCE | compute.instances.getIamPolicy |
| GCP | eai-gcloud-iam-service-accounts-list | cloudidentityv1 | cloudidentity.groups.memberships.list | GOOGLE\_CLOUD\_IAM\_SERVICE\_ACCOUNT | cloudidentity.groups.memberships.searchDirectGroups |
| GCP | eai-gcloud-iam-service-accounts-list | iamv1 | iam.serviceAccounts.get | GOOGLE\_CLOUD\_IAM\_SERVICE\_ACCOUNT | iam.projects.serviceAccounts.get |
| GCP | eai-gcloud-iam-service-accounts-list | iamv1 | iam.serviceAccounts.getIamPolicy | GOOGLE\_CLOUD\_IAM\_SERVICE\_ACCOUNT | iam.projects.serviceAccounts.getIamPolicy |
| GCP | gcloud-access-policy | accesscontextmanager | accesscontextmanager.accessPolicies.accessLevels.list | GOOGLE\_ORG\_ACCESS\_POLICY | accesscontextmanager.accessPolicies.accessLevels.list |
| GCP | gcloud-access-policy | accesscontextmanager | accesscontextmanager.accessPolicies.servicePerimeters.list | GOOGLE\_ORG\_ACCESS\_POLICY | accesscontextmanager.accessPolicies.servicePerimeters.list |
| GCP | gcloud-access-policy | accesscontextmanager | accesscontextmanager.policies.list | GOOGLE\_ORG\_ACCESS\_POLICY | accesscontextmanager.accessPolicies.list |
| GCP | gcloud-access-policy | resourcemanager | resourcemanager.organizations.search | GOOGLE\_ORG\_ACCESS\_POLICY | cloudresourcemanager.organizations.search |
| GCP | gcloud-ai-applications-cmek-config | discoveryengine | discoveryengine.cmekConfigs.list | GCLOUD\_AI\_APPLICATIONS\_CMEK\_CONFIG | discoveryengine.projects.locations.cmekConfigs.list |
| GCP | gcloud-bigquery-dataset-list | cloudassetv1 | cloudasset.assets.searchAllIamPolicies | GOOGLE\_BIGQUERY\_DATASET | cloudasset.searchAllIamPolicies |
| GCP | gcloud-bigquery-dataset-list | cloudassetv1 | cloudasset.assets.searchAllResources | GOOGLE\_BIGQUERY\_DATASET | cloudasset.searchAllResources |
| GCP | gcloud-compute-external-backend-service | compute | compute.backendServices.list | GOOGLE\_CLOUD\_EXTERNAL\_BACKEND\_SERVICE | compute.backendServices.aggregatedList |
| GCP | gcloud-compute-project-info | compute | compute.projects.get | GOOGLE\_CLOUD\_PROJECT\_INFO | compute.projects.get |
| GCP | gcloud-compute-reservation | compute | compute.reservations.getIamPolicy | RESERVATION | compute.reservations.getIamPolicy |
| GCP | gcloud-compute-reservation | compute | compute.reservations.list | RESERVATION | compute.reservations.aggregatedList |
| GCP | gcloud-compute-router | compute | compute.routers.get | GOOGLE\_COMPUTE\_ROUTER | — |
| GCP | gcloud-compute-router | compute | compute.routers.list | GOOGLE\_COMPUTE\_ROUTER | compute.routers.aggregatedList |
| GCP | gcloud-dataplex-entry-type | dataplex | dataplex.entryTypes.getIamPolicy | GCLOUD\_DATAPLEX\_ENTRY\_TYPE | dataplex.projects.locations.entryTypes.getIamPolicy |
| GCP | gcloud-dataplex-entry-type | dataplex | dataplex.entryTypes.list | GCLOUD\_DATAPLEX\_ENTRY\_TYPE | dataplex.projects.locations.entryTypes.list |
| GCP | gcloud-dataplex-lake | dataplex | dataplex.lakes.getIamPolicy | GOOGLE\_DATAPLEX\_LAKE | dataplex.projects.locations.lakes.getIamPolicy |
| GCP | gcloud-dataplex-lake | dataplex | dataplex.lakes.list | GOOGLE\_DATAPLEX\_LAKE | dataplex.projects.locations.lakes.list |
| GCP | gcloud-dns-managed-zone | dns | dns.managedZones.list | GOOGLE\_CLOUD\_DNS\_MANAGED\_ZONE | dns.managedZones.list |
| GCP | gcloud-domain-groups | admindirectory\_v1 | directory.groups.list | GOOGLE\_DOMAIN\_GROUPS | directory.groups.list |
| GCP | gcloud-domain-users | admindirectory\_v1 | directory.groups.list | GOOGLE\_DOMAIN\_USERS | directory.groups.list |
| GCP | gcloud-domain-users | admindirectory\_v1 | directory.users.list | GOOGLE\_DOMAIN\_USERS | directory.users.list |
| GCP | gcloud-gke-backup-backup-plan | gkebackup | gkebackup.backupPlans.getIamPolicy | GCLOUD\_GKE\_BACKUP\_BACKUP\_PLAN | gkebackup.projects.locations.backupPlans.getIamPolicy |
| GCP | gcloud-gke-backup-backup-plan | gkebackup | gkebackup.backupPlans.list | GCLOUD\_GKE\_BACKUP\_BACKUP\_PLAN | gkebackup.projects.locations.backupPlans.list |
| GCP | gcloud-gke-backup-restore-plan | gkebackup | gkebackup.restorePlans.getIamPolicy | GCLOUD\_GKE\_BACKUP\_RESTORE\_PLAN | gkebackup.projects.locations.restorePlans.getIamPolicy |
| GCP | gcloud-gke-backup-restore-plan | gkebackup | gkebackup.restorePlans.list | GCLOUD\_GKE\_BACKUP\_RESTORE\_PLAN | gkebackup.projects.locations.restorePlans.list |
| GCP | gcloud-iam-service-accounts-list | cloudidentityv1 | cloudidentity.groups.memberships.list | GOOGLE\_CLOUD\_IAM\_SERVICE\_ACCOUNT | cloudidentity.groups.memberships.searchDirectGroups |
| GCP | gcloud-iam-service-accounts-list | iamv1 | iam.serviceAccounts.getIamPolicy | GOOGLE\_CLOUD\_IAM\_SERVICE\_ACCOUNT | iam.projects.serviceAccounts.getIamPolicy |
| GCP | gcloud-iam-service-accounts-list | iamv1 | iam.serviceAccounts.list | GOOGLE\_CLOUD\_IAM\_SERVICE\_ACCOUNT | iam.projects.serviceAccounts.list |
| GCP | gcloud-netapp-storage-pool | netapp | netapp.storagePools.list | GCLOUD\_NETAPP\_STORAGE\_POOL | netapp.projects.locations.storagePools.list |
| GCP | gcloud-netapp-volume | netapp | netapp.volumes.list | GCLOUD\_NETAPP\_VOLUME | netapp.projects.locations.volumes.list |
| GCP | gcloud-psc-connection-policy | networkconnectivity | networkconnectivity.serviceConnectionPolicies.list | GCLOUD\_PSC\_CONNECTION\_POLICY | networkconnectivity.projects.locations.serviceConnectionPolicies.list |
| GCP | gcloud-psc-network-attachment | compute | compute.networkAttachments.getIamPolicy | GCLOUD\_PSC\_NETWORK\_ATTACHMENT | compute.networkAttachments.getIamPolicy |
| GCP | gcloud-psc-network-attachment | compute | compute.networkAttachments.list | GCLOUD\_PSC\_NETWORK\_ATTACHMENT | compute.networkAttachments.list |
| GCP | gcloud-psc-service-attachment | compute | compute.serviceAttachments.get | GCLOUD\_PSC\_SERVICE\_ATTACHMENT | — |
| GCP | gcloud-psc-service-attachment | compute | compute.serviceAttachments.list | GCLOUD\_PSC\_SERVICE\_ATTACHMENT | compute.serviceAttachments.list |
| GCP | gcloud-pubsub-snapshot | cloudassetv1 | cloudasset.assets.searchAllIamPolicies | GOOGLE\_PUBSUB\_SNAPSHOT | cloudasset.searchAllIamPolicies |
| GCP | gcloud-pubsub-snapshot | pubsubv1 | pubsub.snapshots.list | GOOGLE\_PUBSUB\_SNAPSHOT | pubsub.projects.snapshots.list |
| GCP | gcloud-vertex-ai-aiplatform-garden-model | publishers | publishers.models.list | VERTEX\_AI\_AIPLATFORM\_GARDEN\_MODEL | aiplatform.publishers.models.list |
| GCP | gcloud-vertex-ai-aiplatform-reasoning-engine | aiplatform | aiplatform.reasoningEngines.getIamPolicy | GCLOUD\_VERTEX\_AI\_AIPLATFORM\_REASONING\_ENGINE | aiplatform.projects.locations.reasoningEngines.getIamPolicy |
| GCP | gcloud-vertex-ai-aiplatform-reasoning-engine | aiplatform | aiplatform.reasoningEngines.list | GCLOUD\_VERTEX\_AI\_AIPLATFORM\_REASONING\_ENGINE | aiplatform.projects.locations.reasoningEngines.list |
| GCP | gcloud-vertex-ai-workbench-instance | notebooks | notebooks.instances.getIamPolicy | WORKBENCH\_INSTANCE | notebooks.projects.locations.instances.getIamPolicy |
| GCP | gcloud-vertex-ai-workbench-instance | notebooks | notebooks.instances.list | WORKBENCH\_INSTANCE | notebooks.projects.locations.instances.list |

## Deprecated API Ingestions

These Cortex Cloud API ingestions were deprecated in the November 2026 release and are no longer collected. If you granted permissions solely for these ingestions, you can revoke them. For the complete list of current API ingestions see the [Cortex Cloud Discovery Catalog](../../platform/readme~k8s.md).

| Cloud Service Provider | RIT Name | Service | Permission Required | Asset Type ID | Action |
|---|---|---|---|---|---|
| Alibaba Cloud | alibaba-cloud-rds-instance | rds | rds:DescribeDBInstanceAttribute | ALIBABA\_CLOUD\_RDS\_INSTANCE | DescribeDBInstanceAttribute |
| Alibaba Cloud | alibaba-cloud-rds-instance | rds | rds:DescribeDBInstanceEncryptionKey | ALIBABA\_CLOUD\_RDS\_INSTANCE | DescribeDBInstanceEncryptionKey |
| Alibaba Cloud | alibaba-cloud-rds-instance | rds | rds:DescribeDBInstanceIPArrayList | ALIBABA\_CLOUD\_RDS\_INSTANCE | DescribeDBInstanceIPArrayList |
| Alibaba Cloud | alibaba-cloud-rds-instance | rds | rds:DescribeDBInstances | ALIBABA\_CLOUD\_RDS\_INSTANCE | DescribeDBInstances |
| Alibaba Cloud | alibaba-cloud-rds-instance | rds | rds:DescribeDBInstanceSSL | ALIBABA\_CLOUD\_RDS\_INSTANCE | DescribeDBInstanceSSL |
| Alibaba Cloud | alibaba-cloud-rds-instance | rds | rds:DescribeDBInstanceTDE | ALIBABA\_CLOUD\_RDS\_INSTANCE | DescribeDBInstanceTDE |
| Alibaba Cloud | alibaba-cloud-rds-instance | rds | rds:DescribeParameters | ALIBABA\_CLOUD\_RDS\_INSTANCE | DescribeParameters |
| Alibaba Cloud | alibaba-cloud-rds-instance | rds | rds:DescribeTags | ALIBABA\_CLOUD\_RDS\_INSTANCE | DescribeTags |
| AWS | aws-elastic-transcoder-pipelines | elastictranscoder | elastictranscoder:ListPipelines | AWS\_ELASTIC\_TRANSCODER\_PIPELINE | ListPipelines |
| Azure | azure-devops-pipelines | Microsoft.DevOps | Microsoft.DevOps/pipelines/read | AZURE\_DEV\_OPS\_PIPELINES | ListBySubscription |
| Azure | azure-orbital-spacecrafts | Microsoft.Orbital | Microsoft.Orbital/Spacecrafts | AZURE\_ORBITAL\_SPACECRAFT | ListBySubscription |
| Azure | azure-orbital-spacecrafts | Microsoft.Orbital | Microsoft.Orbital/spacecrafts/read | AZURE\_ORBITAL\_SPACECRAFT | ListBySubscription |
