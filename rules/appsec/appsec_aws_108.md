# Data exfiltration allowed without resource constraints misconfiguration detected in code
RuleID: APPSEC_AWS_108
Sev: LOW
Cat: IAM
Subcat: Overly Permissive
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-aws-108

## Impact

Data Exfiltration actions allow certain read-only IAM actions without resource constraints, such as s3:GetObject, ssm:GetParameter*, or secretsmanager:GetSecretValue. Unrestricted s3:GetObject permissions has a long history of customer data leaks. ssm:GetParameter* and secretsmanager:GetSecretValue are both used to access secrets. rds:CopyDBSnapshot and rds:CreateDBSnapshot can be used to exfiltrate RDS database contents. For more information, visit the cloudsplaining documentation.

## How to Fix

Resource: AWS::IAM::ManagedPolicy Arguments: Effect + Actions Type: 'AWS::IAM::ManagedPolicy' Properties: ... PolicyDocument: ... Statement: - Effect: Allow Action: - 's3:GetBucketTagging' - - 's3:GetObject' - - 'ssm:GetParameter' - - 'ssm:GetParameters' - - 'ssm:GetParametersByPath' - - 'secretsmanager:GetSecretValue' Resource: '*'
