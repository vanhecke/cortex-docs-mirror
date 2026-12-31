# Athena Workgroup is not encrypted misconfiguration detected in code
RuleID: APPSEC_AWS_159
Sev: MEDIUM
Cat: Storage
Subcat: Encryption
FW: Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-159

## Impact

Athena workgroups support full server-side encryption for all data at rest which should be enabled.

## How to Fix

Resource: aws_athena_workgroup Arguments: result_configuration.encryption_configuration resource "aws_athena_workgroup" "test" { ... + configuration { ... + result_configuration { + output_location = "s3://mys3bucket" + encryption_configuration { + encryption_option = "SSE_KMS" + kms_key_arn = "mykmsarn" } } } }
