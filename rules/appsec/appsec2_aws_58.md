# AWS Neptune cluster deletion protection is disabled misconfiguration detected in code
RuleID: APPSEC2_AWS_58
Sev: LOW
Cat: Public Exposure
Subcat: Database Endpoints
FW: Terraform, Terraform Plan
Prov: AWS
MappedRule: a07cf01a-a77c-4947-ac7f-498e8254b707
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec2-aws-58

## Impact

This rule ensures that AWS Neptune clusters have deletion protection enabled. Deletion Protection safeguards against accidental deletion of AWS resources, allowing for greater data protection and security.

## How to Fix

Resource: aws_neptune_cluster Arguments: deletion_protection To fix this issue, you need to set the 'deletion_protection' parameter to 'true' in the AWS Neptune cluster settings. Secure code example: The above code is secure as it has deletion protection enabled, which prevents accidental removal of AWS resources. resource "aws_neptune_cluster" "example" { cluster_identifier = "example" + deletion_protection = true }
