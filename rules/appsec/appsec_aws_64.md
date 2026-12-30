# AWS Redshift instances are not encrypted misconfiguration detected in code

ID: appsec/appsec_aws_64
Severity: Low
Tags: cortex-cloud, appsec

This rule identifies AWS Redshift instances which are not encrypted. These instances should be encrypted for clusters to help protect data at rest which otherwise can result in a data breach.

## Response

Resource: AWS::Redshift::Cluster Arguments: Properties.Encrypted In order to mitigate this issue, ensure that Encrypted is set to true. Type: "AWS::Redshift::Cluster" Properties: ... + Encrypted: true
