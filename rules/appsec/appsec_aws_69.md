# AWS MQ is publicly accessible misconfiguration detected in code
RuleID: APPSEC_AWS_69
Sev: LOW
Cat: Public Exposure
Subcat: Database Endpoints
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
MappedRule: ac5e8046-6e9f-4eba-8132-9a6500fd760e
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-aws-69

## Impact

This rule identifies the AWS MQ brokers which are publicly accessible. It is advisable to use MQ brokers privately only from within your AWS Virtual Private Cloud (VPC). Ensure that the AWS MQ brokers provisioned in your AWS account are not publicly accessible from the Internet to avoid sensitive data exposure and minimize security risks.

## How to Fix

To fix this issue, ensure that the publicly_accessible property in the aws_mq_broker resource is set to false. Example: Resources: MyMQBroker: Type: AWS::AmazonMQ::Broker Properties: ... PubliclyAccessible: false ... [source,go] resource "aws_mq_broker" "example" { ... publicly_accessible = false ... } CloudFormation To fix this issue, ensure that the PubliclyAccessible property in the AWS::AmazonMQ::Broker resource is set to false. Example:
