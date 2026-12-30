# Data exfiltration allowed without resource constraints misconfiguration detected in code

ID: appsec/appsec_aws_108
Severity: Low
Tags: cortex-cloud, appsec

Data Exfiltration actions allow certain read-only IAM actions without resource constraints, such as s3:GetObject, ssm:GetParameter*, or secretsmanager:GetSecretValue. Unrestricted s3:GetObject permissions has a long history of customer data leaks. ssm:GetParameter* and secretsmanager:GetSecretValue are both used to access secrets. rds:CopyDBSnapshot and rds:CreateDBSnapshot can be used to exfiltrate RDS database contents. For more information, visit the cloudsplaining documentation.

## Response

Resource: AWS::IAM::ManagedPolicy Arguments: Effect + Actions Type: 'AWS::IAM::ManagedPolicy' Properties: ... PolicyDocument: ... Statement: - Effect: Allow Action: - 's3:GetBucketTagging' - - 's3:GetObject' - - 'ssm:GetParameter' - - 'ssm:GetParameters' - - 'ssm:GetParametersByPath' - - 'secretsmanager:GetSecretValue' Resource: '*'
