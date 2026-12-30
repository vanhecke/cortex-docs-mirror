# AI-Related API Key Found in a Publicly Writable Lambda

ID: posture/detection-rules-ai-related-api-key-found-in-a-publicly-writable-lambda
Severity: High
Type: Detection
MITRE: T1552 (T1552) (T1552)
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

The Lambda function contains an AI-related API key in a publicly writable environment, creating a high security risk. This misconfiguration allows unauthorized individuals to modify the Lambda function, which could lead to the compromise of the API key, unauthorized use of AI services, or malicious exploitation of the Lambda's functionality. Ensuring the secure configuration of Lambda resource policy is essential to prevent unauthorized modifications and protect sensitive credentials. This exposure enables a model hijacking attack. Model hijacking occurs when an attacker gains unauthorized access to a deployed AI model. This unauthorized access enables the attacker to manipulate the model's functionality, compromise its performance, or extract proprietary information, leading to intellectual property theft. If the compromised model is hosted on cloud infrastructure, this could also result in maliciously increased model usage, causing significant cost escalations in cloud service billing.

## Response

Manual steps: Lambda Function - Delete the Lambda Function: Navigate to the AWS Lambda console. In the left navigation pane, choose Functions. Select box next to the Lambda function {entity}. Choose Actions, then Delete. Confirm the deletion by typing delete and then choose Delete. Lambda Function - Remove public write access from the Lambda Function: Navigate to the AWS Lambda console. In the left navigation pane, choose Functions. Select the Lambda function {entity}. Select Configuration. In the left panel, select Permissions. Review the statements under Resource-based policy statements and remove all statements that grant public write access.
