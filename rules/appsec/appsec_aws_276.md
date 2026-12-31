# Data Trace is not enabled in the API Gateway Method Settings misconfiguration detected in code
RuleID: APPSEC_AWS_276
Sev: LOW
Cat: Logging
Subcat: Disabled or missing
FW: Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/logging/appsec-aws-276

## Impact

This rule verifies that Data Trace is not enabled in the settings for API Gateway Methods on AWS. If Data Trace is enabled, it could pose a security risk as it allows verbose logging of all data between the client and server. This includes potentially sensitive information like API keys and personal data. Enabling Data Trace can also incur unnecessary costs and hamper performance due to increased logging activities, making it desirable to keep it off.

## How to Fix

Resource: aws_api_gateway_method_settings Arguments: settings.data_trace_enabled To fix this issue, you need to ensure that 'dataTraceEnabled' is set to false in your AWS API Gateway Method Settings. The dataTraceEnabled field provides detailed information about request or response HTTP headers, status codes, and timings which can be very information-intensive. Therefore, it's recommended to disable it so as to not overload your system with too much data. The above code is considered secure because it explicitly sets 'dataTraceEnabled' to false in AWS API Gateway Method Settings. This ensures that no extensive, potentially overwhelming, data is traced and logged. resource "aws_api_gateway_method_settings" "example" { rest_api_id = aws_api_gateway_rest_api.example.id stage_name = aws_api_gateway_deployment.example.stage_name method_path = "*/*" settings { metrics_enabled = false logging_level = "OFF" data_trace_enabled = false } }
