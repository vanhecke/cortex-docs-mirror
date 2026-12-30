# AWS Lambda functions with tracing not enabled misconfiguration detected in code

ID: appsec/appsec_aws_50
Severity: Low
Tags: cortex-cloud, appsec

X-Ray tracing in lambda functions allows you to visualize and troubleshoot errors and performance bottlenecks, and investigate requests that resulted in an error.

## Response

Add the following block to a Terraform Lambda resource to add X-Ray tracing: tracing_config { mode = "Active" }
