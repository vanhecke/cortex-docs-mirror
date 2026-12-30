# AWS MQ is publicly accessible misconfiguration detected in code

ID: appsec/appsec_aws_69
Severity: Low
Tags: cortex-cloud, appsec

This rule identifies the AWS MQ brokers which are publicly accessible. It is advisable to use MQ brokers privately only from within your AWS Virtual Private Cloud (VPC). Ensure that the AWS MQ brokers provisioned in your AWS account are not publicly accessible from the Internet to avoid sensitive data exposure and minimize security risks.

## Response

To fix this issue, ensure that the publicly_accessible property in the aws_mq_broker resource is set to false. Example: Resources: MyMQBroker: Type: AWS::AmazonMQ::Broker Properties: ... PubliclyAccessible: false ... [source,go] resource "aws_mq_broker" "example" { ... publicly_accessible = false ... } CloudFormation To fix this issue, ensure that the PubliclyAccessible property in the AWS::AmazonMQ::Broker resource is set to false. Example:
