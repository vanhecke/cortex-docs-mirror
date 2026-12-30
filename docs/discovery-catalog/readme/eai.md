# Event-based Asset Ingestion (EAI)

Path: Discovery Catalog > Event-based Asset Ingestion (EAI)
Source: https://cortex-docs.paloaltonetworks.com/discovery-catalog/readme/eai
Products: cortex-cloud, cortex-cloud-runtime, cortex-cloud-posture, cortex-xsiam
| API | Service | Permissions |
| --- | --- | --- |
| aws-access-analyzer | AWS Access Analyzer | access-analyzer:ListAnalyzers |
| aws-acm-describe-certificate | AWS Certificate Manager | acm:ListCertificates, acm:DescribeCertificate, acm:ListTagsForCertificate |
| aws-apigateway-get-rest-apis | Amazon API Gateway | apigateway:GET |
| aws-apigateway-get-stages | Amazon API Gateway | apigateway:GET |
| aws-apigateway-method | Amazon API Gateway | apigateway:GET |
| aws-appsync-graphql-api | AWS AppSync | appsync:GetGraphqlApi, appsync:GetApiCache |
| aws-cloudfront-list-distributions | Amazon CloudFront | cloudfront:ListDistributions, cloudfront:GetDistributionConfig, cloudfront:ListTagsForResource |
| aws-cloudtrail-describe-trails | AWS CloudTrail | cloudtrail:DescribeTrails, cloudtrail:ListTags |
| aws-cloudtrail-get-event-selectors | AWS CloudTrail | cloudtrail:GetEventSelectors, cloudtrail:DescribeTrails |
| aws-cloudtrail-get-trail-status | AWS CloudTrail | cloudtrail:GetTrailStatus, cloudtrail:DescribeTrails |
| aws-cloudwatch-describe-alarms | Amazon CloudWatch | cloudwatch:describeAlarms, cloudwatch:ListTagsForResource |
| aws-cloudwatch-log-group | Amazon CloudWatch | logs:DescribeLogGroups, logs:GetDataProtectionPolicy, logs:DescribeSubscriptionFilters, logs:ListTagsForResource |
| aws-configservice-describe-configuration-recorders | AWS Config | config:DescribeConfigurationRecorders, config:DescribeConfigurationRecorderStatus |
| aws-describe-auto-scaling-groups | AWS Auto Scaling | autoscaling:DescribeAutoScalingGroups |
| aws-describe-mount-targets | Amazon EFS | elasticfilesystem:DescribeFileSystems, elasticfilesystem:DescribeMountTargets, elasticfilesystem:DescribeMountTargetSecurityGroups, elasticfilesystem:DescribeTags, elasticfilesystem:DescribeFileSystemPolicy |
| aws-describe-vpc-endpoints | Amazon VPC | ec2:DescribeVpcEndpoints |
| aws-dms-certificate | AWS Database Migration Service | dms:DescribeCertificates, dms:ListTagsForResource |
| aws-dms-endpoint | AWS Database Migration Service | dms:DescribeEndpoints, dms:ListTagsForResource |
| aws-docdb-db-cluster-parameter-group | Amazon DocumentDB | rds:DescribeDBClusterParameters, rds:DescribeDBClusterParameterGroups, rds:ListTagsForResource |
| aws-dynamodb-describe-table | Amazon DynamoDB | dynamodb:ListTables, dynamodb:DescribeContinuousBackups, dynamodb:ListTagsOfResource, dynamodb:GetResourcePolicy, dynamodb:DescribeTable |
| aws-ec2-autoscaling-launch-configuration | AWS Auto Scaling | autoscaling:DescribeLaunchConfigurations |
| aws-ec2-describe-flow-logs | Amazon VPC | ec2:DescribeFlowLogs, ec2:DescribeTags |
| aws-ec2-describe-images | Amazon EC2 | ec2:DescribeImages |
| aws-ec2-describe-instances | Amazon EC2 | ec2:DescribeInstances, ec2:DescribeInstanceStatus, ec2:DescribeInstanceAttribute |
| aws-ec2-describe-internet-gateways | Amazon VPC | ec2:DescribeInternetGateways |
| aws-ec2-describe-network-acls | Amazon VPC | ec2:DescribeNetworkAcls |
| aws-ec2-describe-network-interfaces | Amazon EC2 | ec2:DescribeNetworkInterfaces |
| aws-ec2-describe-route-tables | Amazon VPC | ec2:DescribeRouteTables |
| aws-ec2-describe-security-groups | Amazon VPC | ec2:DescribeSecurityGroups |
| aws-ec2-describe-snapshots | Amazon EC2 | ec2:DescribeSnapshots, ec2:DescribeSnapshotAttribute |
| aws-ec2-describe-subnets | Amazon VPC | ec2:DescribeSubnets |
| aws-ec2-describe-volumes | Amazon EC2 | ec2:DescribeVolumes |
| aws-ec2-describe-vpc-peering-connections | Amazon VPC | ec2:DescribeVpcPeeringConnections |
| aws-ec2-describe-vpcs | Amazon VPC | ec2:DescribeVpcs |
| aws-ec2-describe-vpn-connections | Amazon VPC | ec2:DescribeVpnConnections |
| aws-ec2-describe-vpn-gateways | Amazon VPC | ec2:DescribeVpnGateways |
| aws-ec2-elastic-address | Amazon EC2 | ec2:DescribeAddresses |
| aws-ec2-key-pair | Amazon EC2 | ec2:DescribeKeyPairs |
| aws-ecr-get-repository-policy | Amazon ECR | ecr:DescribeRepositories, ecr:GetRepositoryPolicy, ecr:GetLifecyclePolicy |
| aws-ecr-image | eai-aws-ecr-image | ecr:DescribeImages |
| aws-ecr-public-image | eai-aws-ecr-public-image | ecr-public:DescribeImages, ecr:DescribeRepositories |
| aws-ecr-public-repositories | eai-aws-ecr-public-repositories | ecr-public:DescribeRepositories, ecr-public:GetRepositoryCatalogData, ecr-public:GetRepositoryPolicy, ecr-public:ListTagsForResource |
| aws-ecs-capacity-provider | eai-aws-ecs-capacity-provider | ecs:DescribeCapacityProviders |
| aws-ecs-cluster | Amazon ECS | ecs:DescribeClusters, ecs:ListTagsForResource |
| aws-ecs-container-instance | Amazon ECS | ecs:ListContainerInstances, ecs:DescribeConatinerInstances |
| aws-ecs-service | Amazon ECS | ecs:DescribeServices |
| aws-eks-describe-cluster | Amazon Elastic Kubernetes Service | eks:ListClusters, eks:DescribeCluster, eks:ListTagsForResource, eks:ListFargateProfiles |
| aws-elasticache-cache-clusters | Amazon ElastiCache | elasticache:DescribeCacheClusters |
| aws-elasticache-describe-replication-groups | Amazon ElastiCache | elasticache:DescribeReplicationGroups |
| aws-elb-describe-load-balancers | Amazon Elastic Load Balancing | elasticloadbalancing:DescribeLoadBalancers, elasticloadbalancing:DescribeLoadBalancerPolicies, elasticloadbalancing:DescribeLoadBalancerAttributes, elasticloadbalancing:DescribeTags |
| aws-elbv2-describe-load-balancers | Amazon Elastic Load Balancing | elasticloadbalancing:DescribeLoadBalancers, elasticloadbalancing:DescribeListeners, elasticloadbalancing:DescribeTargetGroups, elasticloadbalancing:DescribeRules, elasticloadbalancing:DescribeTargetHealth, elasticloadbalancing:DescribeTags, elasticloadbalancing:DescribeLoadBalancerAttributes, elasticloadbalancing:DescribeListenerAttributes |
| aws-elbv2-target-group | Amazon Elastic Load Balancing | elasticloadbalancing:DescribeTargetGroups, elasticloadbalancing:DescribeTags |
| aws-emr-security-configuration | Amazon EMR | elasticmapreduce:ListSecurityConfigurations, elasticmapreduce:DescribeSecurityConfiguration |
| aws-es-describe-elasticsearch-domain | Amazon Elasticsearch Service | es:ListDomainNames, es:DescribeElasticsearchDomains |
| aws-es-security-config | eai-aws-es-security-config | aoss:GetSecurityConfig |
| aws-glue-connection | AWS Glue | glue:GetConnection |
| aws-iam-identity-center-account-assignments | eai-aws-iam-identity-center-account-assignments | sso:ListInstances, sso:ListPermissionSets, sso:ListAccountForProvisionedPermissionSet, sso:ListAccountAssignments, sso:DescribePermissionSet |
| aws-identity-store-group-members | eai-aws-identity-store-group-members | sso:ListInstances, identitystore:DescribeGroup, identitystore:ListGroupMemberships |
| aws-identity-store-user | eai-aws-identity-store-user | sso:ListInstances, identitystore:DescribeUser |
| aws-kinesis-firehose-delivery-stream | Amazon Kinesis Firehose | firehose:DescribeDeliveryStream, firehose:ListDeliveryStreams, firehose:ListTagsForDeliveryStream |
| aws-kinesis-list-streams | Amazon Kinesis | kinesis:ListStreams, kinesis:DescribeStream, kinesis:ListTagsForStream |
| aws-kms-get-key-rotation-status | AWS KMS | kms:ListAliases, kms:ListKeys, kms:DescribeKey, kms:GetKeyRotationStatus, kms:ListKeyPolicies, kms:GetKeyPolicy, kms:ListResourceTags |
| aws-lambda-list-functions | eai-aws-lambda-list-functions | lambda:GetFunction, lambda:GetPolicy, lambda:ListTags, lambda:GetFunctionUrlConfig, lambda:GetFunctionRecursionConfig |
| aws-logs-describe-metric-filters | Amazon CloudWatch | logs:DescribeMetricFilters |
| aws-mq-broker | Amazon MQ | mq:ListBrokers, mq:DescribeBroker |
| aws-neptune-db-cluster | Amazon Neptune | rds:DescribeDBClusters, rds:ListTagsForResource |
| aws-opensearch-serverless-collection | eai-aws-opensearch-serverless-collection | aoss:BatchGetCollection, aoss:ListTagsForResource |
| aws-rds-db-cluster | Amazon RDS | rds:DescribeDBClusters |
| aws-rds-db-cluster-parameter-group | Amazon RDS | rds:DescribeDBClusterParameters, rds:DescribeDBClusterParameterGroups, rds:ListTagsForResource |
| aws-rds-db-cluster-snapshots | Amazon RDS | rds:DescribeDBClusterSnapshots, rds:DescribeDBClusterSnapshotAttributes |
| aws-rds-describe-db-instances | Amazon RDS | rds:DescribeDBInstances, rds:ListTagsForResource |
| aws-rds-describe-db-snapshots | Amazon RDS | rds:DescribeDBSnapshots, rds:DescribeDBSnapshotAttributes |
| aws-rds-describe-event-subscriptions | Amazon RDS | rds:DescribeEventSubscriptions |
| aws-route53-list-hosted-zones | Amazon Route53 | route53:ListResourceRecordSets, route53:GetDNSSEC, route53:GetHostedZone, route53:ListTagsForResource |
| aws-s3api-get-bucket-acl | eai-aws-s3api-get-bucket-acl | s3:GetAccelerateConfiguration, s3:GetAccountPublicAccessBlock, s3:GetAnalyticsConfiguration, s3:GetBucketCORS, s3:GetBucketLocation, s3:GetBucketLogging, s3:GetBucketNotification, s3:GetBucketObjectLockConfiguration, s3:GetBucketOwnershipControls, s3:GetBucketVersioning, s3:GetBucketWebsite, s3:GetEncryptionConfiguration, s3:GetBucketPublicAccessBlock, s3:ListBuckets, cloudformation:GetResource, s3:GetBucketAcl, s3:GetBucketTagging, s3:GetBucketPolicy, s3:GetBucketPolicyStatus, s3:GetLifecycleConfiguration |
| aws-sagemaker-notebook-instance | Amazon SageMaker | sagemaker:ListNotebookInstances, sagemaker:DescribeNotebookInstance, sagemaker:ListTags |
| aws-secretsmanager-describe-secret | AWS Secrets Manager | secretsmanager:ListSecrets, secretsmanager:GetResourcePolicy |
| aws-sns-get-topic-attributes | Amazon SNS | sns:ListTopics, sns:GetTopicAttributes |
| aws-sqs-get-queue-attributes | Amazon SQS | sqs:ListQueues, sqs:GetQueueAttributes |
| aws-ssm-parameter | AWS Systems Manager | ssm:DescribeParameters, ssm:ListTagsForResource |
| aws-vpc-dhcp-options | Amazon VPC | ec2:DescribeDhcpOptions |
| aws-vpc-nat-gateway | Amazon VPC | ec2:DescribeNatGateways |
| aws-vpc-transit-gateway | Amazon VPC | ec2:DescribeTransitGateways |
| aws-vpc-transit-gateway-route-table | Amazon VPC | ec2:DescribeTransitGatewayRouteTables, ec2:SearchTransitGatewayRoutes |
| aws-waf-classic-global-web-acl-resource | AWS WAF | waf:ListWebACLs, waf:GetWebACL, waf:ListTagsForResource, waf:GetLoggingConfiguration |
| aws-waf-classic-web-acl-resource | AWS WAF | waf-regional:ListWebACLs, waf-regional:ListResourcesForWebACL, waf-regional:GetLoggingConfiguration |
| aws-waf-v2-global-web-acl-resource | AWS WAF | wafv2:GetWebACL, wafv2:ListTagsForResource, wafv2:GetLoggingConfiguration |
| aws-waf-v2-web-acl-resource | AWS WAF | wafv2:ListWebACLs, wafv2:ListResourcesForWebACL, wafv2:GetLoggingConfiguration |
| azure-container-registry | eai-azure-container-registry | Microsoft.ContainerRegistry/registries, Microsoft.ContainerRegistry/webhooks, Microsoft.ContainerRegistry/repository |
| azure-event-hub-cluster | Azure Event Hubs Clusters | Microsoft.EventHub/clusters/read |
| azure-frontdoor-waf-policy | Azure Frontdoor WAF policy | Microsoft.Network/frontDoorWebApplicationFirewallPolicies/read |
| azure-service-bus-topic-subscription | Azure Service Bus Topic Subscriptions | Microsoft.ServiceBus/namespaces/topics/subscriptions/read |
| gcloud-ai-platform-job | Google AI Platform | ml.jobs.getIamPolicy, ml.jobs.get |
| gcloud-api-key | Google API Keys | apikeys.keys.get |
| gcloud-apigateway-gateway | Google API Gateway | apigateway.gateways.getIamPolicy, apigateway.gateways.get |
| gcloud-armor-security-policy | Google Cloud Armor | compute.securityPolicies.get |
| gcloud-artifact-registry-image | eai-gcloud-artifact-registry-image | artifactregistry.repositories.dockerImages.get |
| gcloud-artifact-registry-repository | eai-gcloud-artifact-registry-repository | artifactregistry.repositories.get, artifactregistry.repositories.getIamPolicy |
| gcloud-bigquery-table | Google BigQuery | bigquery.tables.get, bigquery.tables.getIamPolicy |
| gcloud-bigtable-instance-list | eai-gcloud-bigtable-instance-list | bigtableadmin.instances.get, bigtableadmin.instances.getIamPolicy |
| gcloud-bigtable-table | eai-gcloud-bigtable-table | bigtable.tables.get, bigtable.tables.getIamPolicy, bigtable.tables.list |
| gcloud-cloud-function | Google Cloud Function | cloudfunctions.functions.getIamPolicy, cloudfunctions.functions.get |
| gcloud-cloud-run-services-list | Google Cloud Run | run.services.get, run.services.getIamPolicy |
| gcloud-composer-environment | Google Cloud Composer | composer.environments.get |
| gcloud-compute-firewall-rules-list | Google VPC | compute.firewalls.get |
| gcloud-compute-image | Google Compute Engine | compute.images.get, compute.images.getIamPolicy |
| gcloud-compute-instance-template | Google Compute Engine | compute.instanceTemplates.get, compute.instanceTemplates.getIamPolicy |
| gcloud-compute-instances-list | Google Compute Engine | compute.instances.get, compute.instances.getEffectiveFirewalls, compute.instances.getIamPolicy, compute.disks.get |
| gcloud-compute-interfaces-list | Google Compute Engine | compute.networks.list |
| gcloud-compute-networks-list | Google VPC | compute.networks.get |
| gcloud-compute-networks-subnets-list | Google VPC | compute.subnetworks.get |
| gcloud-compute-router | Google Compute Engine | compute.routers.get |
| gcloud-compute-ssl-policies | Google Cloud Load Balancing | compute.sslPolicies.get |
| gcloud-compute-target-https-proxies | Google Cloud Load Balancing | compute.targetHttpsProxies.get |
| gcloud-compute-target-ssl-proxy | Google Compute Engine | compute.targetSslProxies.get |
| gcloud-container-describe-clusters | Google Kubernetes Engine | container.clusters.get |
| gcloud-dataproc-clusters-list | Google Dataproc Clusters | dataproc.clusters.getIamPolicy, dataproc.clusters.get |
| gcloud-healthcare-dataset | Google HealthCare | healthcare.datasets.get, healthcare.datasets.getIamPolicy |
| gcloud-iam-service-accounts-keys-list | Google Cloud IAM | iam.serviceAccountKeys.get, policyanalyzer.serviceAccountKeyLastAuthenticationActivities.query |
| gcloud-iam-service-accounts-list | Google Cloud IAM | iam.serviceAccounts.get, iam.serviceAccounts.getIamPolicy, cloudidentity.groups.memberships.list |
| gcloud-kms-crypto-keys-list | Google Cloud KMS | cloudkms.cryptoKeys.get, cloudkms.cryptoKeys.getIamPolicy |
| gcloud-kms-keyring-list | Google Cloud KMS | cloudkms.keyRings.get, cloudkms.keyRings.getIamPolicy |
| gcloud-logging-metric | Google Stackdriver Monitoring | monitoring.metricDescriptors.get, logging.logMetrics.get |
| gcloud-logging-sinks-list | Google Stackdriver Logging | logging.sinks.get |
| gcloud-monitoring-policies-list | Google Stackdriver Monitoring | monitoring.alertPolicies.get |
| gcloud-projects-get-iam-policy | eai-gcloud-projects-get-iam-policy | resourcemanager.projects.getIamPolicy |
| gcloud-projects-get-iam-user | eai-gcloud-projects-get-iam-user | resourcemanager.projects.getIamPolicy |
| gcloud-pubsub-subscription | Google Pubsub | pubsub.subscriptions.get, pubsub.subscriptions.getIamPolicy |
| gcloud-pubsub-topic | Google Pubsub | pubsub.topics.get, pubsub.topics.getIamPolicy |
| gcloud-redis-instances-list | Google Cloud Memorystore | redis.instances.get |
| gcloud-sql-instances-list | Google Cloud SQL | cloudsql.instances.get |
| gcloud-sql-virtual-network-interface | Google Cloud SQL | cloudsql.instances.get |
| gcloud-ssl-certificate | Google Compute Engine | compute.sslCertificates.get |
| gcloud-storage-buckets-list | Google Cloud Storage | storage.buckets.get, storage.buckets.getIamPolicy |
| gcp-compute-disk-list | Google Compute Engine | compute.disks.get, compute.disks.getIamPolicy |
