# AWS API Gateway caching is disabled misconfiguration detected in code
RuleID: APPSEC_AWS_120
Sev: LOW
Cat: Compute
Subcat: Unsanctioned Resource Or Type
FW: CloudFormation, Terraform
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/compute/appsec-aws-120

## Impact

This checks that all methods in an Amazon API Gateway stage to ensure that they have caching enabled. As AWS puts it "With caching, you can reduce the number of calls made to your endpoint and also improve the latency of requests to your API" and so if you need to minimise those, this will help. See the AWS docs for more information: https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-caching.html

## How to Fix

Resource: AWS::ApiGateway::Stage Arguments: CacheClusterEnabled Resources: Prod: Type: AWS::ApiGateway::Stage Properties: ... + CacheClusterEnabled: True
