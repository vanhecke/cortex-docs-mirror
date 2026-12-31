# AWS RDS cluster not configured with IAM authentication misconfiguration detected in code
RuleID: APPSEC_AWS_162
Sev: LOW
Cat: IAM
Subcat: Authentication Policies
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
MappedRule: f79f0e00-fcf1-49ef-ab0c-b3db225b086d
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-aws-162

## Impact

This rule identifies RDS clusters that are not configured with IAM authentication. If you enable IAM authentication you don't need to store user credentials in the database, because authentication is managed externally using IAM. IAM database authentication provides the network traffic to and from database clusters is encrypted using Secure Sockets Layer (SSL), Centrally manage access to your database resources and Profile credentials instead of a password, for greater security.

## How to Fix

Resource: AWS::RDS::DBCluster Arguments: Properties.EnableIAMDatabaseAuthentication Resources: Enabled: Type: 'AWS::RDS::DBCluster' Properties: ... + EnableIAMDatabaseAuthentication: true
