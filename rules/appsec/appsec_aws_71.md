# AWS Redshift database does not have audit logging enabled misconfiguration detected in code
RuleID: APPSEC_AWS_71
Sev: LOW
Cat: Logging
Subcat: Disabled or missing
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
MappedRule: 91c941aa-d110-4b33-9934-aadd86b1a4d9
Tags: cortex-cloud; appsec
src: iac-security/logging/appsec-aws-71

## Impact

Amazon Redshift logs information about connections and user activities in your database. These logs help you to monitor the database for security and troubleshooting purposes, a process often referred to as database auditing. The logs are stored in Amazon S3 buckets. These provide convenient access with data security features for users who are responsible for monitoring activities in the database. Enabling S3 bucket logging on Redshift databases allows you to capture all events which may affect the database, this is useful in security and incident response workflows.

## How to Fix

Resource: AWS::Redshift::Cluster Arguments: Properties.BucketName Type: "AWS::Redshift::Cluster" Properties: ... + LoggingProperties: + BucketName: "your_bucket"
