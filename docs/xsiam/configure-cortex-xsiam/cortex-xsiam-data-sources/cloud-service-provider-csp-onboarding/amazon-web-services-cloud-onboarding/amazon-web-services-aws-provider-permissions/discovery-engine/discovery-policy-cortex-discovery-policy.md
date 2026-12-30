# Discovery Policy (Cortex-DISCOVERY-Policy)

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Amazon Web Services cloud onboarding > Amazon Web Services (AWS) provider permissions > Discovery Engine permissions > Discovery Policy (Cortex-DISCOVERY-Policy)
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/discovery-engine/discovery-policy-cortex-discovery-policy
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/discovery-engine/discovery-policy-cortex-discovery-policy
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/discovery-engine/discovery-policy-cortex-discovery-policy
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/discovery-engine/discovery-policy-cortex-discovery-policy
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/discovery-engine/discovery-policy-cortex-discovery-policy
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Amazon Web Services (AWS) permissions that Cortex XSIAM requests for the Discovery Policy (Cortex-DISCOVERY-Policy) in the Discovery Engine capability.

**Attached to `CortexPlatformRole`**

A customer-managed policy that extends the Base capability's asset discovery coverage beyond what the AWS-managed `ReadOnlyAccess` and `SecurityAudit` policies cover.

|  |  |
| --- | --- |
| Created when | Mandatory. Deployed alongside the Base capability. |
| Attached to | `CortexPlatformRole` |
| Read/write profile | Read-only |

**`Cortex-DISCOVERY-Policy` permissions:**

| Permission | Purpose |
| --- | --- |
| apigateway:GET | Retrieve API Gateway resource configurations including REST APIs, stages, and deployments. Cortex XSIAM uses this permission to discover API Gateway assets and assess their security configurations. |
| appsync:GetApiCache | Retrieve AppSync API cache configuration details. Cortex XSIAM uses this permission to inventory AppSync resources and evaluate caching security settings. |
| athena:GetCapacityReservation | Retrieve Athena capacity reservation details. Cortex XSIAM uses this permission to inventory Athena analytics resources for security posture assessment. |
| athena:GetNamedQuery | Retrieve details of a saved Athena named query. Cortex XSIAM uses this permission to discover Athena query resources and assess data access patterns. |
| athena:ListCapacityReservations | List Athena capacity reservations in the account. Cortex XSIAM uses this permission to discover all Athena capacity resources for asset inventory. |
| athena:ListDatabases | List databases within an Athena data catalog. Cortex XSIAM uses this permission to inventory Athena database resources for security posture assessment. |
| athena:ListDataCatalogs | List Athena data catalogs in the account. Cortex XSIAM uses this permission to discover data catalog resources and assess data governance configurations. |
| athena:ListNamedQueries | List saved Athena named queries. Cortex XSIAM uses this permission to discover Athena query resources for asset inventory. |
| backup:DescribeFramework | Retrieve details of an AWS Backup framework. Cortex XSIAM uses this permission to assess backup compliance frameworks and evaluate data protection posture. |
| backup:DescribeReportPlan | Retrieve details of an AWS Backup report plan. Cortex XSIAM uses this permission to evaluate backup reporting configurations for compliance assessment. |
| backup:ListFrameworks | List AWS Backup frameworks in the account. Cortex XSIAM uses this permission to discover backup compliance frameworks for security posture assessment. |
| backup:ListReportPlans | List AWS Backup report plans in the account. Cortex XSIAM uses this permission to discover backup reporting configurations for compliance assessment. |
| backup:ListTags | List tags associated with AWS Backup resources. Cortex XSIAM uses this permission to correlate backup resources with organizational tagging policies. |
| batch:DescribeSchedulingPolicies | Retrieve details of AWS Batch scheduling policies. Cortex XSIAM uses this permission to inventory Batch compute resources and assess scheduling configurations. |
| batch:ListSchedulingPolicies | List AWS Batch scheduling policies in the account. Cortex XSIAM uses this permission to discover Batch scheduling resources for asset inventory. |
| cloudwatch:DescribeAlarms | Retrieve information about all CloudWatch alarms configured in the account. Cortex XSIAM uses this to assess monitoring coverage and identify gaps in alerting configurations as part of asset discovery. This read-only operation provides visibility into alarm states and thresholds without modifying any monitoring settings. |
| codebuild:BatchGetReportGroups | Retrieve details of CodeBuild report groups. Cortex XSIAM uses this permission to inventory CI/CD reporting resources and assess build pipeline configurations. |
| codebuild:ListReportGroups | List CodeBuild report groups in the account. Cortex XSIAM uses this permission to discover CI/CD reporting resources for asset inventory. |
| codedeploy:BatchGetApplications | Retrieve details of CodeDeploy applications. Cortex XSIAM uses this permission to inventory deployment applications and assess CI/CD security configurations. |
| codedeploy:GetDeploymentConfig | Retrieve a CodeDeploy deployment configuration. Cortex XSIAM uses this permission to evaluate deployment configurations for security best practices. |
| codedeploy:GetDeploymentGroup | Retrieve details of a CodeDeploy deployment group. Cortex XSIAM uses this permission to assess deployment group configurations and target environment settings. |
| codedeploy:ListApplications | List CodeDeploy applications in the account. Cortex XSIAM uses this permission to discover deployment applications for CI/CD asset inventory. |
| codedeploy:ListDeploymentConfigs | List CodeDeploy deployment configurations. Cortex XSIAM uses this permission to discover deployment configurations for CI/CD asset inventory. |
| codedeploy:ListDeploymentGroups | List deployment groups for a CodeDeploy application. Cortex XSIAM uses this permission to discover deployment targets for CI/CD asset inventory. |
| codedeploy:ListTagsForResource | List tags for CodeDeploy resources. Cortex XSIAM uses this permission to correlate CodeDeploy resources with organizational tagging policies. |
| comprehend:ListEntityRecognizers | List Amazon Comprehend entity recognizers. Cortex XSIAM uses this permission to discover machine learning resources for asset inventory and security assessment. |
| comprehend:ListTagsForResource | List tags for Amazon Comprehend resources. Cortex XSIAM uses this permission to correlate Comprehend resources with organizational tagging policies. |
| comprehendmedical:ListEntitiesDetectionV2Jobs | List entity detection jobs in Amazon Comprehend Medical. Cortex XSIAM uses this to discover and inventory healthcare AI resources in the account as part of comprehensive asset discovery. This read-only operation ensures visibility into AI/ML workloads without affecting any running jobs. |
| config:DescribeAggregationAuthorizations | Retrieve AWS Config aggregation authorization details. Cortex XSIAM uses this permission to assess cross-account Config aggregation settings for compliance monitoring. |
| connect-campaigns:DescribeCampaign | Retrieve details about a specific Amazon Connect outbound campaign. Cortex XSIAM uses this to inventory contact center resources and assess their configurations as part of asset discovery. This read-only operation does not modify any campaign settings. |
| connect-campaigns:ListCampaigns | Provide a summary of all Amazon Connect outbound campaigns in the account. Cortex XSIAM uses this to discover and inventory contact center resources for comprehensive security posture assessment. This read-only operation does not affect any campaign configurations. |
| controltower:GetLandingZone | Retrieve configuration details for an AWS Control Tower landing zone. Cortex XSIAM uses this to assess Control Tower governance configurations and understand the multi-account management setup as part of asset discovery. This read-only operation does not modify any landing zone settings. |
| controltower:ListLandingZones | List all AWS Control Tower landing zones in the account. Cortex XSIAM uses this to discover Control Tower deployments and assess governance configurations as part of comprehensive asset discovery. This read-only operation provides visibility into multi-account management without making changes. |
| controltower:ListTagsForResource | List tags associated with AWS Control Tower resources. Cortex XSIAM uses this to understand resource organization, ownership, and classification as part of asset discovery. This read-only operation helps maintain comprehensive visibility into resource metadata. |
| directconnect:DescribeConnections | List all AWS Direct Connect connections and their attributes in the account. Cortex XSIAM uses this to inventory hybrid connectivity resources and assess network configurations for security posture management. This read-only operation does not modify any connection settings. |
| directconnect:DescribeDirectConnectGateways | Retrieve details about AWS Direct Connect gateways. Cortex XSIAM uses this to discover and inventory network connectivity configurations as part of comprehensive asset discovery. This read-only operation provides visibility into hybrid network architecture without making changes. |
| directconnect:DescribeVirtualInterfaces | Display all virtual interfaces configured for the AWS account. Cortex XSIAM uses this to inventory Direct Connect configurations and assess network connectivity for security analysis. This read-only operation does not modify any virtual interface settings. |
| ds:DescribeDirectories | Retrieve information about AWS Directory Service directories in the account. Cortex XSIAM uses this to discover Active Directory configurations and assess identity infrastructure as part of asset discovery. This read-only operation provides visibility into directory services without modifying any settings. |
| ds:ListLogSubscriptions | List log subscriptions for AWS Directory Service directories. Cortex XSIAM uses this permission to assess directory logging configurations for identity security monitoring. |
| ds:ListTagsForResource | List tags associated with a specific AWS Directory Service resource. Cortex XSIAM uses this to understand directory resource organization and ownership as part of asset discovery. This read-only operation helps maintain comprehensive visibility into resource metadata. |
| ecs:DescribeCapacityProviders | Retrieve details of ECS capacity providers. Cortex XSIAM uses this permission to inventory container compute capacity resources for security assessment. |
| forecast:ListTagsForResource | List tags associated with an Amazon Forecast resource. Cortex XSIAM uses this to understand ML resource organization and ownership as part of comprehensive asset discovery. This read-only operation provides visibility into resource metadata without affecting any Forecast configurations. |
| glue:GetBlueprint | Retrieve details about an AWS Glue blueprint. Cortex XSIAM uses this to inventory ETL configurations and assess data pipeline setups as part of asset discovery. This read-only operation does not modify any Glue resources. |
| glue:GetBlueprintRun | Retrieve details about a specific AWS Glue blueprint run. Cortex XSIAM uses this to assess Glue workflow executions and understand data pipeline activity as part of asset discovery. This read-only operation does not affect any running workflows. |
| glue:GetBlueprintRuns | List execution history for AWS Glue blueprint runs. Cortex XSIAM uses this to discover Glue execution history and assess data pipeline activity patterns as part of asset discovery. This read-only operation does not modify any Glue resources. |
| glue:GetConnection | Retrieve details of a Glue data connection. Cortex XSIAM uses this permission to assess data integration connection configurations and security settings. |
| glue:GetConnections | List Glue data connections in the account. Cortex XSIAM uses this permission to discover data integration endpoints and evaluate their security posture. |
| glue:GetMLTransforms | List Glue machine learning transforms. Cortex XSIAM uses this permission to discover ML data processing resources for asset inventory. |
| glue:GetSecurityConfigurations | Retrieve security configurations for AWS Glue. Cortex XSIAM uses this to assess Glue encryption and security settings, ensuring data pipeline security as part of asset discovery. This read-only operation provides visibility into security configurations without making changes. |
| glue:GetTags | Retrieve tags for Glue resources. Cortex XSIAM uses this permission to correlate data pipeline resources with organizational tagging policies. |
| glue:ListBlueprints | List all AWS Glue blueprints in the account. Cortex XSIAM uses this to discover Glue ETL configurations and inventory data pipeline resources as part of comprehensive asset discovery. This read-only operation does not modify any Glue resources. |
| guardduty:DescribePublishingDestination | Retrieve details of a GuardDuty finding export destination. Cortex XSIAM uses this permission to assess threat detection reporting configurations for security monitoring. |
| guardduty:ListDetectors | List GuardDuty detectors in the account. Cortex XSIAM uses this permission to discover threat detection resources and verify GuardDuty is enabled. |
| guardduty:ListPublishingDestinations | List GuardDuty finding export destinations. Cortex XSIAM uses this permission to assess threat detection reporting configurations for security monitoring. |
| imagebuilder:GetDistributionConfiguration | Retrieve an EC2 Image Builder distribution configuration. Cortex XSIAM uses this permission to assess image distribution settings for security posture evaluation. |
| imagebuilder:GetImage | Retrieve details of an EC2 Image Builder image. Cortex XSIAM uses this permission to assess image configurations and identify security-relevant build settings. |
| imagebuilder:GetWorkflow | Retrieve details of an EC2 Image Builder workflow. Cortex XSIAM uses this permission to assess image build workflow configurations for security evaluation. |
| imagebuilder:ListDistributionConfigurations | List EC2 Image Builder distribution configurations. Cortex XSIAM uses this permission to discover image distribution resources for asset inventory. |
| imagebuilder:ListImageBuildVersions | List build versions for an EC2 Image Builder image. Cortex XSIAM uses this permission to inventory image build history for security assessment. |
| imagebuilder:ListImages | List EC2 Image Builder images. Cortex XSIAM uses this permission to discover image resources for asset inventory and security assessment. |
| imagebuilder:ListWorkflows | List EC2 Image Builder workflows. Cortex XSIAM uses this permission to discover image build workflow resources for asset inventory. |
| kafka:ListClustersV2 | List Amazon MSK (Managed Streaming for Apache Kafka) clusters. Cortex XSIAM uses this permission to discover streaming data resources for asset inventory and security assessment. |
| lakeformation:DescribeLakeFormationIdentityCenterConfiguration | Retrieve the AWS Lake Formation Identity Center configuration. Cortex XSIAM uses this to assess data lake access configurations and identity governance as part of asset discovery. This read-only operation does not modify any Lake Formation settings. |
| lakeformation:GetLFTag | Retrieve details about a specific AWS Lake Formation tag. Cortex XSIAM uses this to understand data lake governance configurations and tag-based access control as part of asset discovery. This read-only operation does not modify any Lake Formation resources. |
| lakeformation:ListLFTags | List all AWS Lake Formation tags in the account. Cortex XSIAM uses this to discover Lake Formation tag configurations and assess data governance policies as part of asset discovery. This read-only operation provides visibility into tag-based access controls without making changes. |
| logs:DescribeSubscriptionFilters | List CloudWatch Logs subscription filters. Cortex XSIAM uses this permission to assess log delivery configurations for security monitoring evaluation. |
| logs:GetDataProtectionPolicy | Retrieve the data protection policy for a CloudWatch Logs log group. Cortex XSIAM uses this permission to assess sensitive data protection configurations for compliance evaluation. |
| logs:ListTagsLogGroup | List tags for a CloudWatch Logs log group. Cortex XSIAM uses this permission to correlate log group resources with organizational tagging policies. |
| memorydb:DescribeSnapshots | Retrieve information about Amazon MemoryDB cluster snapshots. Cortex XSIAM uses this to inventory in-memory database backups and assess data protection configurations as part of asset discovery. This read-only operation does not modify any snapshot settings. |
| memorydb:DescribeSubnetGroups | Retrieve a list of Amazon MemoryDB subnet groups. Cortex XSIAM uses this to assess MemoryDB network configurations and understand database connectivity as part of asset discovery. This read-only operation does not modify any network settings. |
| mq:DescribeConfiguration | Retrieve details of an Amazon MQ broker configuration. Cortex XSIAM uses this permission to assess message broker configuration settings for security evaluation. |
| mq:ListConfigurations | List Amazon MQ broker configurations. Cortex XSIAM uses this permission to discover message broker configuration resources for asset inventory. |
| quicksight:DescribeUser | Retrieve details of a QuickSight user. Cortex XSIAM uses this permission to assess business intelligence user configurations for access security evaluation. |
| quicksight:DescribeVPCConnection | Retrieve details of a QuickSight VPC connection. Cortex XSIAM uses this permission to assess business intelligence network connectivity for security evaluation. |
| quicksight:ListUsers | List QuickSight users in the account. Cortex XSIAM uses this permission to discover business intelligence user accounts for access security assessment. |
| quicksight:ListVPCConnections | List QuickSight VPC connections. Cortex XSIAM uses this permission to discover business intelligence network connections for security assessment. |
| rds:DescribeDBClusterSnapshots | List RDS database cluster snapshots. Cortex XSIAM uses this permission to discover database snapshots for data security posture management scanning. |
| rds:DescribeDBSubnetGroups | List RDS database subnet groups. Cortex XSIAM uses this permission to assess database network configurations and subnet placement for security evaluation. |
| rds:DescribeGlobalClusters | List RDS global database clusters. Cortex XSIAM uses this permission to discover cross-region database deployments for security posture assessment. |
| rds:ListTagsForResource | List tags for RDS resources. Cortex XSIAM uses this permission to correlate database resources with organizational tagging policies. |
| redshift:DescribeClusterSubnetGroups | List Redshift cluster subnet groups. Cortex XSIAM uses this permission to assess data warehouse network configurations for security evaluation. |
| redshift:DescribeEndpointAccess | List Redshift endpoint access configurations. Cortex XSIAM uses this permission to assess data warehouse endpoint exposure for network security evaluation. |
| redshift-serverless:GetEndpointAccess | Retrieve details of a Redshift Serverless endpoint access configuration. Cortex XSIAM uses this permission to assess serverless data warehouse endpoint exposure for security evaluation. |
| redshift-serverless:GetNamespace | Retrieve details of a Redshift Serverless namespace. Cortex XSIAM uses this permission to assess serverless data warehouse configurations for security evaluation. |
| redshift-serverless:ListEndpointAccess | List Redshift Serverless endpoint access configurations. Cortex XSIAM uses this permission to assess serverless data warehouse endpoint exposure for security evaluation. |
| redshift-serverless:ListNamespaces | List Redshift Serverless namespaces. Cortex XSIAM uses this permission to discover serverless data warehouse resources for asset inventory. |
| redshift-serverless:ListSnapshots | List Redshift Serverless snapshots. Cortex XSIAM uses this permission to inventory serverless data warehouse snapshots for data protection assessment. |
| redshift-serverless:ListTagsForResource | List tags for Redshift Serverless resources. Cortex XSIAM uses this permission to correlate serverless data warehouse resources with organizational tagging policies. |
| sagemaker:DescribeDataQualityJobDefinition | Retrieve details of a SageMaker data quality monitoring job definition. Cortex XSIAM uses this permission to assess ML data quality monitoring configurations for security evaluation. |
| sagemaker:DescribeFeatureGroup | Retrieve details of a SageMaker feature group. Cortex XSIAM uses this permission to inventory ML feature store resources for data security assessment. |
| sagemaker:DescribeFlowDefinition | Retrieve details of a SageMaker human review workflow definition. Cortex XSIAM uses this permission to assess ML workflow configurations for security evaluation. |
| sagemaker:DescribeModelPackageGroup | Retrieve details of a SageMaker model package group. Cortex XSIAM uses this permission to inventory ML model registry resources for security assessment. |
| sagemaker:DescribePipeline | Retrieve details of a SageMaker ML pipeline. Cortex XSIAM uses this permission to assess ML pipeline configurations for security evaluation. |
| sagemaker:DescribeProject | Retrieve details of a SageMaker project. Cortex XSIAM uses this permission to inventory ML project resources for security posture assessment. |
| sagemaker:ListDataQualityJobDefinitions | List SageMaker data quality monitoring job definitions. Cortex XSIAM uses this permission to discover ML data quality monitoring resources for asset inventory. |
| sagemaker:ListFeatureGroups | List SageMaker feature groups. Cortex XSIAM uses this permission to discover ML feature store resources for data security assessment. |
| sagemaker:ListFlowDefinitions | List SageMaker human review workflow definitions. Cortex XSIAM uses this permission to discover ML workflow resources for asset inventory. |
| sagemaker:ListImages | List SageMaker container images. Cortex XSIAM uses this permission to discover ML container image resources for security assessment. |
| sagemaker:ListModelPackageGroups | List SageMaker model package groups. Cortex XSIAM uses this permission to discover ML model registry resources for asset inventory. |
| sagemaker:ListProjects | List SageMaker projects. Cortex XSIAM uses this permission to discover ML project resources for asset inventory. |
| sagemaker:ListTags | List tags for SageMaker resources. Cortex XSIAM uses this permission to correlate ML resources with organizational tagging policies. |
| securityhub:GetFindingAggregator | Retrieve a Security Hub finding aggregator configuration. Cortex XSIAM uses this permission to assess cross-region security finding aggregation for posture evaluation. |
| securityhub:ListFindingAggregators | List Security Hub finding aggregators. Cortex XSIAM uses this permission to discover security finding aggregation configurations for posture assessment. |
| s3vectors:GetIndex | Retrieve the configuration of an S3 vector index, such as its dimension, distance metric, and encryption settings. Cortex XSIAM uses this permission to inventory vector indexes and assess their security configuration. This read-only operation does not return any vector data. |
| s3vectors:GetVectorBucket | Retrieve the configuration of an S3 vector bucket, including its encryption settings. Cortex XSIAM uses this permission to inventory vector buckets and assess their security configuration. |
| s3vectors:GetVectorBucketPolicy | Retrieve the resource-based access policy of an S3 vector bucket. Cortex XSIAM uses this permission to identify vector buckets that are publicly accessible or shared across accounts. This read-only operation does not modify the policy. |
| s3vectors:ListIndexes | List the vector indexes in an S3 vector bucket. Cortex XSIAM uses this permission to discover vector indexes for asset inventory. |
| s3vectors:ListTagsForResource | List the tags of S3 vector buckets and indexes. Cortex XSIAM uses this permission to correlate S3 Vectors resources with organizational tagging policies. |
| s3vectors:ListVectorBuckets | List the S3 vector buckets in the account. Cortex XSIAM uses this permission to discover the vector stores your AI applications use, so you get visibility into AI data across your environment. |
| servicecatalog:DescribePortfolio | Retrieve details of a Service Catalog portfolio. Cortex XSIAM uses this permission to assess service governance configurations for security evaluation. |
| servicecatalog:SearchProvisionedProducts | Search for provisioned Service Catalog products. Cortex XSIAM uses this permission to discover provisioned service resources for asset inventory and governance assessment. |
| ssm:ListResourceDataSync | List Systems Manager resource data sync configurations. Cortex XSIAM uses this permission to assess systems management data synchronization for security monitoring. |
| workspaces:DescribeTags | List tags associated with Amazon WorkSpaces resources. Cortex XSIAM uses this to understand WorkSpaces resource organization and ownership as part of asset discovery. This read-only operation provides visibility into resource metadata without affecting any WorkSpaces configurations. |
| workspaces:DescribeWorkspaceDirectories | Retrieve details about Amazon WorkSpaces directories. Cortex XSIAM uses this to inventory WorkSpaces directory configurations and assess identity integration as part of asset discovery. This read-only operation does not modify any directory settings. |
| workspaces:DescribeWorkspaces | List and describes Amazon WorkSpaces instances in the account. Cortex XSIAM uses this to discover virtual desktop resources and assess their configurations for security posture management. This read-only operation does not modify any WorkSpaces settings. |
| xray:GetGroups | Retrieve X-Ray trace groups. Cortex XSIAM uses this permission to discover application tracing configurations for observability asset inventory. |
| xray:GetSamplingRules | Retrieve X-Ray sampling rules. Cortex XSIAM uses this permission to assess application tracing sampling configurations for observability evaluation. |
| xray:ListTagsForResource | List tags for X-Ray resources. Cortex XSIAM uses this permission to correlate application tracing resources with organizational tagging policies. |
