# AI Agent Uses Lambda Function with Administrative Permissions
Sev: Medium
Type: Detection
Cat: POSTURE
Module: AISPM
Assets: AWS_BEDROCK_AGENT_ALIAS
Clouds: AWS
GenFinding: no
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ai-agent-uses-lambda-function-with-administrative-permissions

## Description

Identifies Bedrock Agents which use Lambda Function with Administrative permissions. Administrative permissions grant extensive access to the environment and are generally not required by an AI Agent. Granting such permissions to an AI agent increases the potential blast radius in the event of a compromise. AI agents should be granted only the minimal permissions necessary to perform their intended functions.

## Remediation

Manual steps: AWS Bedrock Agent Alias - Change the Lambda function execution role: Navigate to the Lambda dashboard in the AWS environment. Select the {entity} Lambda function. Under Configuration tab, select Permissions on the left panel. Click on Edit and change the execution role to a less privileged role. AWS Bedrock Agent Alias - Switch to a less privileged Lambda function: Navigate to the Amazon Bedrock console. In the left navigation pane, Under build choose Agents. select the agent {entity}. Click on Edit in Agent builder and choose the action group {entity} under Action groups. Under Select Lambda function choose a less privileged Lambda function and click Save and exit.
