# AWS Lambda functions with tracing not enabled misconfiguration detected in code
RuleID: APPSEC_AWS_50
Sev: LOW
Cat: Compute
Subcat: Unsanctioned Resource Or Type
FW: Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/compute/appsec-aws-50

## Impact

X-Ray tracing in lambda functions allows you to visualize and troubleshoot errors and performance bottlenecks, and investigate requests that resulted in an error.

## How to Fix

Add the following block to a Terraform Lambda resource to add X-Ray tracing: tracing_config { mode = "Active" }
