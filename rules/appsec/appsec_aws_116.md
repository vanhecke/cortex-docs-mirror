# AWS Lambda function is not configured for a DLQ misconfiguration detected in code

ID: appsec/appsec_aws_116
Severity: Low
Tags: cortex-cloud, appsec

Setting up a DLQ offers the possibility to investigate errors or failed requests to the connected Lambda function. As an alternative it is possible to configure an on-failure destination target, which forwards a failed event to a DLQ, SNS Topic, Lambda function or EventBridge. It is always important to understand why your application/function failed and to ensure that no data was dropped or compromised. Lambda functions are often used to process security related data like CloudTrail events and a failed delivery to a dependent system can result in an unnoticed security breach.

## Response

Resource: AWS::Lambda::Function Arguments: Properties.DeadLetterConfig Type: AWS::Lambda::Function Properties: ... + DeadLetterConfig: + TargetArn: "test"
