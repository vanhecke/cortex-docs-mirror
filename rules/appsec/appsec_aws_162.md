# AWS RDS cluster not configured with IAM authentication misconfiguration detected in code

ID: appsec/appsec_aws_162
Severity: Low
Tags: cortex-cloud, appsec

This rule identifies RDS clusters that are not configured with IAM authentication. If you enable IAM authentication you don't need to store user credentials in the database, because authentication is managed externally using IAM. IAM database authentication provides the network traffic to and from database clusters is encrypted using Secure Sockets Layer (SSL), Centrally manage access to your database resources and Profile credentials instead of a password, for greater security.

## Response

Resource: AWS::RDS::DBCluster Arguments: Properties.EnableIAMDatabaseAuthentication Resources: Enabled: Type: 'AWS::RDS::DBCluster' Properties: ... + EnableIAMDatabaseAuthentication: true
