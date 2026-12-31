# RDS database does not have IAM authentication enabled misconfiguration detected in code
RuleID: APPSEC_AWS_161
Sev: MEDIUM
Cat: IAM
Subcat: Authentication Policies
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-aws-161

## Impact

IAM authentication uses AWS Identity and Access Management (IAM) to authenticate users and applications that connect to your RDS database. This can be more secure than traditional password-based authentication, as it allows you to use IAM policies and multi-factor authentication to control access to your database.

## How to Fix

Resource: "AWS::RDS::DBInstance Arguments: Properties.EnableIAMDatabaseAuthentication Resources: DB: Type: 'AWS::RDS::DBInstance' Properties: Engine: 'mysql' # or 'postgres' ... + EnableIAMDatabaseAuthentication: true
