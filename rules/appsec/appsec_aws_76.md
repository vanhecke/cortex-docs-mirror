# API Gateway does not have access logging enabled misconfiguration detected in code
RuleID: APPSEC_AWS_76
Sev: LOW
Cat: Logging
Subcat: Disabled or missing
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/logging/appsec-aws-76

## Impact

Enabling the custom access logging option in API Gateway allows delivery of custom logs to CloudWatch Logs, which can be analyzed using CloudWatch Logs Insights. Using custom domain names in Amazon API Gateway allows insights into requests sent to each custom domain name. If there is more than one custom domain name mapped to a single API, understanding the quantity and type of requests by domain name may help understand request patterns.

## How to Fix

Resource: AWS::ApiGateway::Stage Arguments: Properties.AccessLogSettings.DestinationArn Resources: MyStage: Type: AWS::ApiGateway::Stage Properties: ... AccessLogSetting: DestinationArn: 'arn:aws:logs:us-east-1:123456789:log-group:example-log-group' Format: "..." ...
