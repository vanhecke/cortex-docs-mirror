# Redshift clusters are not using the default database name. misconfiguration detected in code
RuleID: APPSEC_AWS_320
Sev: MEDIUM
Cat: Compute
Subcat: Overprovisioned
FW: Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/compute/appsec-aws-320

## Impact

This rule is checking to ensure that Redshift clusters are not using the default database name. Using the default database name in AWS Redshift clusters can pose a security risk as it can be easily guessed by malicious actors. They could potentially gain unauthorized access to your database if other security measures are weak or compromised. For enhanced security, it is recommended to use a unique database name that cannot be easily guessed.

## How to Fix

Resource: aws_redshift_cluster Arguments: database_name To fix the issue, you need to ensure that your Redshift clusters are not using the default database name. You should specify a unique name for every Redshift cluster you create. resource "aws_redshift_cluster" "default" { cluster_identifier = "tf-redshift-cluster" database_name = "my_db" }
