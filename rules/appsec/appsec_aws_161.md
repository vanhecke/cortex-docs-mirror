# RDS database does not have IAM authentication enabled misconfiguration detected in code

ID: appsec/appsec_aws_161
Severity: Medium
Tags: cortex-cloud, appsec

IAM authentication uses AWS Identity and Access Management (IAM) to authenticate users and applications that connect to your RDS database. This can be more secure than traditional password-based authentication, as it allows you to use IAM policies and multi-factor authentication to control access to your database.

## Response

Resource: "AWS::RDS::DBInstance Arguments: Properties.EnableIAMDatabaseAuthentication Resources: DB: Type: 'AWS::RDS::DBInstance' Properties: Engine: 'mysql' # or 'postgres' ... + EnableIAMDatabaseAuthentication: true
