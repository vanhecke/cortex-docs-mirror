# AWS MQBroker audit logging is disabled misconfiguration detected in code

ID: appsec/appsec_aws_197
Severity: Low
Tags: cortex-cloud, appsec

This rule ensures that Amazon MQ Brokers have audit logging enabled. Audit logging is crucial for tracking access and changes to your MQ Brokers, thereby providing visibility into security-relevant events and supporting compliance requirements. This rule checks whether the logs property is configured to enable audit logging. Note that audit logging is not supported for RabbitMQ engine types.

## Response

To fix this issue, ensure that the Audit property in the Logs configuration of the AWS::AmazonMQ::Broker resource is set to true, unless the engine type is RabbitMQ. Example: Resources: MyMQBroker: Type: AWS::AmazonMQ::Broker Properties: ... Logs: Audit: true ...
