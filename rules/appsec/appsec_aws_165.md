# Dynamodb point in time recovery is not enabled for global tables misconfiguration detected in code
RuleID: APPSEC_AWS_165
Sev: MEDIUM
Cat: Storage
Subcat: Backups
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-165

## Impact

Enabling point-in-time recovery (PITR) for Amazon DynamoDB global tables can help to protect against data loss due to accidental write or delete operations, or due to data corruption. With PITR enabled, you can restore a global table to any point in time within the specified recovery window (typically up to 35 days). This can be helpful if you need to undo unintended changes or recover from data corruption.

## How to Fix

Resource: AWS::DynamoDB::GlobalTable Arguments: Properties.DistributionConfig.Logging/Bucket Resources: MyCloudFrontDistribution: Type: AWS::DynamoDB::GlobalTable Properties: ... Replicas: + - PointInTimeRecoverySpecification: + - PointInTimeRecoveryEnabled
