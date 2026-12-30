# AWS Neptune cluster deletion protection is disabled misconfiguration detected in code

ID: appsec/appsec2_aws_58
Severity: Low
Tags: cortex-cloud, appsec

This rule ensures that AWS Neptune clusters have deletion protection enabled. Deletion Protection safeguards against accidental deletion of AWS resources, allowing for greater data protection and security.

## Response

Resource: aws_neptune_cluster Arguments: deletion_protection To fix this issue, you need to set the 'deletion_protection' parameter to 'true' in the AWS Neptune cluster settings. Secure code example: The above code is secure as it has deletion protection enabled, which prevents accidental removal of AWS resources. resource "aws_neptune_cluster" "example" { cluster_identifier = "example" + deletion_protection = true }
