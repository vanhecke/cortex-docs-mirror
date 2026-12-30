# SQS policy allows all actions misconfiguration detected in code

ID: appsec/appsec_aws_72
Severity: Low
Tags: cortex-cloud, appsec

This rule ensures that AWS SQS policies are configured to limit permissions to specific actions, avoiding the use of unrestricted wildcards like (*), in adherence to the principle of least privilege. By restricting actions to only those necessary for your application, you mitigate the risk of unauthorized access and potential misuse of your SQS queue.

## Response

Arguments: aws_sqs_queue_policy Attribute: policy.Statement.Action In the following example, the IAM policy is configured to allow only the sqs:SendMessage action, restricting access to the SQS queue. This helps prevent unauthorized actions and enhances security. resource "aws_sqs_queue_policy" "example" { ... policy = <<POLICY { ... "Statement": [ { "Sid": "Example", "Effect": "Allow", - "Action" = "*", + "Action": ["sqs:SendMessage"], ... } ] } POLICY }
