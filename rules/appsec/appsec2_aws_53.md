# AWS API gateway request parameter is not validated misconfiguration detected in code

ID: appsec/appsec2_aws_53
Severity: Low
Tags: cortex-cloud, appsec

This rule detects whether the AWS API Gateway has request validation enabled. Request validation is crucial for ensuring that the input parameters of each request to the API Gateway are properly validated, which helps prevent security vulnerabilities such as injection attacks and data breaches.

## Response

Resource: aws_api_gateway_method Arguments: request_validator_id To fix this issue, add the request_validator_id argument to the aws_api_gateway_method resource in your Terraform code. This argument configures request validation settings for the API Gateway method. Make sure to specify the required input parameters and their validation requirements. Secure code example: The above code is secure based on the rule because it configures the request_validator_id argument in the aws_api_gateway_method resource. resource "aws_api_gateway_method" "MyDemoMethod" { rest_api_id = aws_api_gateway_rest_api.MyDemoAPI.id resource_id = aws_api_gateway_resource.MyDemoResource.id http_method = "GET" authorization = "NONE" + request_validator_id = example.id }
