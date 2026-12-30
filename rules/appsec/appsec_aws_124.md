# AWS CloudFormation stack configured without SNS topic misconfiguration detected in code

ID: appsec/appsec_aws_124
Severity: Low
Tags: cortex-cloud, appsec

Enabling event notifications for your AWS CloudFormation stacks can help you to monitor and track changes to your stacks. When event notifications are enabled, CloudFormation will send a message to an Amazon Simple Notification Service (SNS) topic each time a stack event occurs. By doing so, you will improve your visibility and automation processes (if desired).

## Response

Resource: aws_cloudformation_stack Arguments: notification_arns resource "aws_cloudformation_stack" "default" { name = "networking-stack" ... + notification_arns = ["arn1", "arn2"] }
