# AI-Related API Key Found in Unencrypted Lambda Environment Variables
Sev: High
Type: Detection
Cat: POSTURE
Module: AISPM
Assets: LAMBDA_FUNCTION
Clouds: AWS
GenFinding: no
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ai-related-api-key-found-in-unencrypted-lambda-environment-variables

## Description

The Lambda function contains an AI-related API key stored in unencrypted environment variables, which significantly increases the risk of unauthorized access. This exposure can lead to the misuse of the API key, such as unauthorized access to AI services, data exfiltration, or service disruption. Proper encryption and secure storage of sensitive credentials are critical to mitigating this risk and ensuring the integrity of the cloud environment. This exposure enables a model hijacking attack. Model hijacking occurs when an attacker gains unauthorized access to a deployed AI model. This unauthorized access enables the attacker to manipulate the model's functionality, compromise its performance, or extract proprietary information, leading to intellectual property theft. If the compromised model is hosted on cloud infrastructure, this could also result in maliciously increased model usage, causing significant cost escalations in cloud service billing.

## Remediation

Manual steps: Lambda Function - Delete the Lambda Function: Navigate to the AWS Lambda console. In the left navigation pane, choose Functions. Select box next to the Lambda function {entity}. Choose Actions, then Delete. Confirm the deletion by typing delete and then choose Delete. Lambda Function - Encrypt the Lambda environment variables with Customer Master Key: Navigate to the AWS Lambda console. In the left navigation pane, choose Functions. Select the Lambda function {entity}. Select Configuration. In the left panel, select Environment variables, and click Edit. Under Encrption configuration, select Use a customer master key, and choose the key you want to use. Click Save.
