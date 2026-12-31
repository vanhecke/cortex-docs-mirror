# AI Agent Uses Publicly Writeable Serverless Function
Sev: High
Type: Detection
Cat: POSTURE
Module: AISPM
Assets: AWS_BEDROCK_AGENT_ALIAS
Clouds: AWS
GenFinding: no
Tactic: TA0001 (TA0001)
Tech: T1078 (T1078)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ai-agent-uses-publicly-writeable-serverless-function

## Description

The Bedrock agent is using a publicly writable Lambda function as one of its tools. This allows unauthorized users to modify the function's code, potentially injecting malicious logic or altering its behavior.

## Remediation

Manual steps: AWS Bedrock Agent Alias - Remove public write access from the Lambda Function: Navigate to the AWS Lambda console. In the left navigation pane, choose Functions. Select the Lambda function {entity}. Select Configuration. In the left panel, select Permissions. Review the statements under Resource-based policy statements and remove all statements that grant public write access.
