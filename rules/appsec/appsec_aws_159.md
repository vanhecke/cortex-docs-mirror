# Athena Workgroup is not encrypted misconfiguration detected in code

ID: appsec/appsec_aws_159
Severity: Medium
Tags: cortex-cloud, appsec

Athena workgroups support full server-side encryption for all data at rest which should be enabled.

## Response

Resource: aws_athena_workgroup Arguments: result_configuration.encryption_configuration resource "aws_athena_workgroup" "test" { ... + configuration { ... + result_configuration { + output_location = "s3://mys3bucket" + encryption_configuration { + encryption_option = "SSE_KMS" + kms_key_arn = "mykmsarn" } } } }
