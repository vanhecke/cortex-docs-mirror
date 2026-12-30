# Phase 2: Provision the AWS resources

Path: AWS Manual Onboarding Guide > Phase 2: Provision the AWS resources
Source: https://cortex-docs.paloaltonetworks.com/amazon-web-services-manual-onboarding/readme/phase-2-provision-the-aws-resources
Products: cortex-cloud
Part: 2 of 4
### Set up your variables

Set these shell variables before running any commands. Use these examples, but replace the placeholder values with the identifiers provided by Cortex for your environment and with the external ID values that you choose.

```shell
# Identifiers provided by Cortex
OUTPOST_ROLE_ARN="arn:aws:iam::237422644089:role/gcp_saas_role"
AUDIENCE="cortex-audit-logs"
COLLECTOR_SA_ID="116501907218496843752"

# External IDs that you choose. Replace these values with your own and record them in the manual_details section of the identifiers file.
EXTERNAL_ID="replace-with-your-external-id"  # Used in Step 2.2
SCANNER_EXTERNAL_ID="replace-with-your-scanner-external-id"  # Used in Step 2.7. Required only if you enabled a scanning capability.

# Your AWS environment
AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
AWS_REGION=$(aws configure get region)
CLOUDTRAIL_BUCKET="your-cloudtrail-bucket-name"
CLOUDTRAIL_SNS_ARN="arn:aws:sns:${AWS_REGION}:${AWS_ACCOUNT_ID}:your-cloudtrail-topic"
CLOUDTRAIL_KMS_ARN=""  # The KMS key used by CloudTrail

# Resource names (choose your own naming convention)
SQS_QUEUE_NAME="cortex-cloudtrail-logs-queue"
LOGS_ROLE_NAME="cortex-logs-ingestion-role"
DISCOVERY_POLICY_NAME="Cortex-DISCOVERY-Policy-m-a-<lcaas>"  # Replace <lcaas> with your Cortex tenant ID
CORTEX_ROLE_NAME="CortexPlatformRole"
```

### Step 2.1: Create the Cortex Discovery Custom Policy

Create a custom permission set (IAM managed policy) that gives Cortex read access to AWS services not covered by the standard AWS read-only policies. This includes services like API Gateway, AppSync, Backup, Batch, CodeBuild, GuardDuty, SageMaker, and others.

Use the following to create the policy to be added to the platform role. Name the policy according to the following naming convention: `Cortex-DISCOVERY-Policy-m-a-<lcaas>` where `<lcaas>` is the Cortex tenant ID.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "apigateway:GET",
        "appsync:GetApiCache",
        "athena:GetCapacityReservation",
        "athena:GetNamedQuery",
        "athena:ListCapacityReservations",
        "athena:ListDatabases",
        "athena:ListDataCatalogs",
        "athena:ListNamedQueries",
        "backup:DescribeFramework",
        "backup:DescribeReportPlan",
        "backup:ListFrameworks",
        "backup:ListReportPlans",
        "backup:ListTags",
        "batch:DescribeSchedulingPolicies",
        "batch:ListSchedulingPolicies",
        "bedrock-agentcore:GetAgentRuntime",
        "bedrock-agentcore:GetAgentRuntimeEndpoint",
        "bedrock-agentcore:GetCodeInterpreter",
        "bedrock-agentcore:GetGateway",
        "bedrock-agentcore:GetGatewayTarget",
        "bedrock-agentcore:GetHarness",
        "bedrock-agentcore:ListAgentRuntimeEndpoints",
        "bedrock-agentcore:ListAgentRuntimeVersions",
        "bedrock-agentcore:ListAgentRuntimes",
        "bedrock-agentcore:ListCodeInterpreters",
        "bedrock-agentcore:ListGatewayTargets",
        "bedrock-agentcore:ListGateways",
        "bedrock-agentcore:ListHarnesses",
        "bedrock-agentcore:ListTagsForResource",
        "cloudwatch:describeAlarms",
        "codebuild:BatchGetReportGroups",
        "codebuild:ListReportGroups",
        "codedeploy:BatchGetApplications",
        "codedeploy:GetDeploymentConfig",
        "codedeploy:GetDeploymentGroup",
        "codedeploy:ListApplications",
        "codedeploy:ListDeploymentConfigs",
        "codedeploy:ListDeploymentGroups",
        "codedeploy:ListTagsForResource",
        "comprehend:ListEntityRecognizers",
        "comprehend:ListTagsForResource",
        "comprehendmedical:ListEntitiesDetectionV2Jobs",
        "config:DescribeAggregationAuthorizations",
        "connect-campaigns:DescribeCampaign",
        "connect-campaigns:ListCampaigns",
        "controltower:GetLandingZone",
        "controltower:ListLandingZones",
        "controltower:ListTagsForResource",
        "directconnect:DescribeConnections",
        "directconnect:DescribeDirectConnectGateways",
        "directconnect:DescribeVirtualInterfaces",
        "ds:DescribeDirectories",
        "ds:ListLogSubscriptions",
        "ds:ListTagsForResource",
        "ecs:DescribeCapacityProviders",
        "forecast:ListTagsForResource",
        "glue:GetBlueprint",
        "glue:GetBlueprintRun",
        "glue:GetBlueprintRuns",
        "glue:GetMLTransforms",
        "glue:GetSecurityConfigurations",
        "glue:GetTags",
        "glue:GetConnection",
        "glue:GetConnections",
        "glue:ListBlueprints",
        "guardduty:DescribePublishingDestination",
        "guardduty:ListDetectors",
        "guardduty:ListPublishingDestinations",
        "imagebuilder:GetDistributionConfiguration",
        "imagebuilder:GetImage",
        "imagebuilder:GetWorkflow",
        "imagebuilder:ListDistributionConfigurations",
        "imagebuilder:ListImageBuildVersions",
        "imagebuilder:ListImages",
        "imagebuilder:ListWorkflows",
        "kafka:ListClustersV2",
        "lakeformation:DescribeLakeFormationIdentityCenterConfiguration",
        "lakeformation:GetLFTag",
        "lakeformation:ListLFTags",
        "logs:DescribeSubscriptionFilters",
        "logs:GetDataProtectionPolicy",
        "memorydb:DescribeSnapshots",
        "memorydb:DescribeSubnetGroups",
        "mq:DescribeConfiguration",
        "mq:ListConfigurations",
        "quicksight:DescribeUser",
        "quicksight:DescribeVPCConnection",
        "quicksight:ListUsers",
        "quicksight:ListVPCConnections",
        "rds:DescribeDBClusterSnapshots",
        "rds:DescribeDBSubnetGroups",
        "rds:DescribeGlobalClusters",
        "rds:ListTagsForResource",
        "redshift-serverless:GetEndpointAccess",
        "redshift-serverless:GetNamespace",
        "redshift-serverless:ListEndpointAccess",
        "redshift-serverless:ListNamespaces",
        "redshift-serverless:ListSnapshots",
        "redshift-serverless:ListTagsForResource",
        "redshift:DescribeClusterSubnetGroups",
        "redshift:DescribeEndpointAccess",
        "s3vectors:ListVectorBuckets",
        "s3vectors:ListTagsForResource",
        "s3vectors:ListIndexes",
        "s3vectors:GetVectorBucketPolicy",
        "s3vectors:GetVectorBucket",
        "s3vectors:GetIndex",
        "sagemaker:DescribeApp",
        "sagemaker:DescribeCodeRepository",
        "sagemaker:DescribeDataQualityJobDefinition",
        "sagemaker:DescribeDomain",
        "sagemaker:DescribeFeatureGroup",
        "sagemaker:DescribeFlowDefinition",
        "sagemaker:DescribeModelPackageGroup",
        "sagemaker:DescribeNotebookInstance",
        "sagemaker:DescribeNotebookInstanceLifecycleConfig",
        "sagemaker:DescribePipeline",
        "sagemaker:DescribeProject",
        "sagemaker:DescribeSpace",
        "sagemaker:DescribeStudioLifecycleConfig",
        "sagemaker:DescribeTrainingJob",
        "sagemaker:DescribeUserProfile",
        "sagemaker:ListAppImageConfigs",
        "sagemaker:ListApps",
        "sagemaker:ListCodeRepositories",
        "sagemaker:ListDataQualityJobDefinitions",
        "sagemaker:ListDomains",
        "sagemaker:ListFeatureGroups",
        "sagemaker:ListFlowDefinitions",
        "sagemaker:ListImages",
        "sagemaker:ListModelPackageGroups",
        "sagemaker:ListNotebookInstanceLifecycleConfigs",
        "sagemaker:ListNotebookInstances",
        "sagemaker:ListProjects",
        "sagemaker:ListSpaces",
        "sagemaker:ListStudioLifecycleConfigs",
        "sagemaker:ListTags",
        "sagemaker:ListTrainingJobs",
        "sagemaker:ListUserProfiles",
        "securityhub:GetFindingAggregator",
        "securityhub:ListFindingAggregators",
        "servicecatalog:DescribePortfolio",
        "servicecatalog:SearchProvisionedProducts",
        "ssm:ListResourceDataSync",
        "workspaces:DescribeTags",
        "workspaces:DescribeWorkspaceDirectories",
        "workspaces:DescribeWorkspaces",
        "xray:GetGroups",
        "xray:GetSamplingRules",
        "xray:ListTagsForResource"
      ],
      "Resource": "*"
    }
  ]
}
```

### Step 2.2: Create the Cortex Platform Role

The Cortex Platform Role is the main IAM role (a set of permissions) that Cortex uses to access your AWS account. The role is configured so that only Cortex is allowed to use it, based on the specific OutpostRoleArn and ExternalID values. This setup relies on "cross-account role assumption," allowing Cortex to run in a different account while safely acting on your behalf in your account.

> **Note:** **Note:** If you enabled Data Security Posture Management (DSPM) in the AWS onboarding wizard in Cortex (Phase 1), the trust policy below also includes a second statement that allows the `export.rds.amazonaws.com` AWS service principal to assume this role. This is required for DSPM's RDS snapshot export feature (see the DSPM subsection of [Step 2.8](#step-2.8-additional-permissions-required)). If you did not enable DSPM, you can omit that second statement.

````shell
# Create trust policy
cat > /tmp/cortex-trust-policy.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "${OUTPOST_ROLE_ARN}"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "sts:ExternalId": "${EXTERNAL_ID}"
        }
      }
    },
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "export.rds.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF

# Create the role
aws iam create-role \
  --role-name "${CORTEX_ROLE_NAME}" \
  --assume-role-policy-document file:///tmp/cortex-trust-policy.json \
  --tags Key=managed_by,Value=paloaltonetworks

# Attach AWS managed policies
aws iam attach-role-policy --role-name "${CORTEX_ROLE_NAME}" \
  --policy-arn "arn:aws:iam::aws:policy/ReadOnlyAccess"
aws iam attach-role-policy --role-name "${CORTEX_ROLE_NAME}" \
  --policy-arn "arn:aws:iam::aws:policy/AmazonMemoryDBReadOnlyAccess"
aws iam attach-role-policy --role-name "${CORTEX_ROLE_NAME}" \
  --policy-arn "arn:aws:iam::aws:policy/SecurityAudit"
aws iam attach-role-policy --role-name "${CORTEX_ROLE_NAME}" \
  --policy-arn "arn:aws:iam::aws:policy/AmazonSQSReadOnlyAccess"
aws iam attach-role-policy --role-name "${CORTEX_ROLE_NAME}" \
  --policy-arn "arn:aws:iam::aws:policy/AWSOrganizationsReadOnlyAccess"

# Attach the custom discovery policy created in Step 1
DISCOVERY_POLICY_ARN="arn:aws:iam::${AWS_ACCOUNT_ID}:policy/${DISCOVERY_POLICY_NAME}"
aws iam attach-role-policy --role-name "${CORTEX_ROLE_NAME}" \
  --policy-arn "${DISCOVERY_POLICY_ARN}"
```
````

### Step 2.3: Create the SQS Queue for CloudTrail Logs

Create the SQS queue, the "mailbox" in the delivery chain. This queue sits between the CloudTrail SNS topic (the bulletin board) and Cortex (the reader). When CloudTrail saves a new log file to S3, it notifies SNS. SNS forwards that notification to this queue and Cortex picks it up and fetches the log file.

```shell
aws sqs create-queue \
  --queue-name "${SQS_QUEUE_NAME}" \
  --tags managed_by=paloaltonetworks 

SQS_QUEUE_ARN="arn:aws:sqs:${AWS_REGION}:${AWS_ACCOUNT_ID}:${SQS_QUEUE_NAME}"
SQS_QUEUE_URL=$(aws sqs get-queue-url --queue-name "${SQS_QUEUE_NAME}" --query QueueUrl --output text)
```

### Step 2.4: Set the SQS Queue Policy

By default, the SQS queue (mailbox) does not accept messages from other AWS services. This step adds a permission rule that explicitly allows the CloudTrail SNS topic to put messages into the queue. Without this rule, the SNS → SQS part of the delivery chain would be blocked.

```shell
aws sqs set-queue-attributes \
  --queue-url "${SQS_QUEUE_URL}" \
  --attributes "$(cat <<EOF
{"Policy":"{\"Version\":\"2012-10-17\",\"Statement\":[{\"Effect\":\"Allow\",\"Principal\":{\"Service\":\"sns.amazonaws.com\"},\"Action\":\"SQS:SendMessage\",\"Resource\":\"${SQS_QUEUE_ARN}\",\"Condition\":{\"ArnEquals\":{\"aws:SourceArn\":\"${CLOUDTRAIL_SNS_ARN}\"}}}]}"}
EOF
)"
```

### Step 2.5: Subscribe the SQS Queue to the CloudTrail SNS Topic

Connect the SQS queue (mailbox) to the CloudTrail SNS topic (bulletin board). After this step, the full delivery chain is active: CloudTrail → S3 Bucket → SNS → SQS. Cortex will start receiving notifications about new log files as soon as the ingestion role (Step 2.6) is created.

```shell
aws sns subscribe \
  --topic-arn "${CLOUDTRAIL_SNS_ARN}" \
  --protocol sqs \
  --notification-endpoint "${SQS_QUEUE_ARN}"
```

### Step 2.6: Create the CloudTrail Logs Ingestion Role

Create the IAM role that Cortex uses to actually read the log files. This role gives Cortex permission to:

* Read log files from the S3 bucket (the storage folder where CloudTrail saves logs).
* Pick up and delete messages from the SQS queue (the mailbox).

This role uses a special trust method called Web Identity Federation (WIF). It allows Cortex's Google Cloud service account to use this AWS role directly, without needing a separate AWS user or password.

```shell
# Create trust policy (web identity federation via Google OIDC)
cat > /tmp/logs-trust-policy.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "accounts.google.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "accounts.google.com:oaud": "${AUDIENCE}",
          "accounts.google.com:sub": "${COLLECTOR_SA_ID}"
        }
      }
    }
  ]
}
EOF

# Build inline policy
cat > /tmp/logs-inline-policy.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::${CLOUDTRAIL_BUCKET}",
        "arn:aws:s3:::${CLOUDTRAIL_BUCKET}/*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:GetQueueAttributes",
        "sqs:ChangeMessageVisibility"
      ],
      "Resource": "${SQS_QUEUE_ARN}"
    },{
      "Effect": "Allow",
      "Action": ["kms:Decrypt"],
      "Resource": "${CLOUDTRAIL_KMS_ARN}"
    }
  ]
}
EOF

# Create the role
aws iam create-role \
  --role-name "${LOGS_ROLE_NAME}" \
  --assume-role-policy-document file:///tmp/logs-trust-policy.json \
  --tags Key=managed_by,Value=paloaltonetworks

# Attach the inline policy
aws iam put-role-policy \
  --role-name "${LOGS_ROLE_NAME}" \
  --policy-name "CloudTrailReadAccessPolicy" \
  --policy-document file:///tmp/logs-inline-policy.json
```

### Step 2.7: Create the Scanner Role (Optional — Outpost Scanning)

If you enabled data security scanning (DSPM), registry scanning, or serverless scanning in the AWS onboarding wizard in Cortex (Phase 1), you must create an additional IAM role that the Cortex scanner assumes. This role has its own trust policy with a separate external ID that you choose (`SCANNER_EXTERNAL_ID`).

```shell
# Scanner role variables provided by Cortex
SCANNER_PRINCIPAL_ARN='["arn:aws:iam::1234:role/scanner_of_serverless","arn:aws:iam::1234:role/registry_scanner","arn:aws:iam::1234:role/dspm_scanner"]'
# Scanner role name (choose your own naming convention)
SCANNER_ROLE_NAME='cortex-scanner-role'

# Create scanner trust policy
cat > /tmp/scanner-trust-policy.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": ${SCANNER_PRINCIPAL_ARN}
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "sts:ExternalId": "${SCANNER_EXTERNAL_ID}"
        }
      }
    }
  ]
}
EOF

# Create the scanner role
aws iam create-role \
  --role-name "${SCANNER_ROLE_NAME}" \
  --assume-role-policy-document file:///tmp/scanner-trust-policy.json \
  --tags Key=managed_by,Value=paloaltonetworks

# Attach read-only policies (same as platform role)
aws iam attach-role-policy --role-name "${SCANNER_ROLE_NAME}" \
  --policy-arn "arn:aws:iam::aws:policy/ReadOnlyAccess"
```

