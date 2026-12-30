# AI Agent Uses Publicly Writeable Serverless Function

ID: posture/detection-rules-ai-agent-uses-publicly-writeable-serverless-function
Severity: High
Type: Detection
MITRE: T1078 (T1078) (T1078)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

The Bedrock agent is using a publicly writable Lambda function as one of its tools. This allows unauthorized users to modify the function's code, potentially injecting malicious logic or altering its behavior.

## Response

Manual steps: AWS Bedrock Agent Alias - Remove public write access from the Lambda Function: Navigate to the AWS Lambda console. In the left navigation pane, choose Functions. Select the Lambda function {entity}. Select Configuration. In the left panel, select Permissions. Review the statements under Resource-based policy statements and remove all statements that grant public write access.
