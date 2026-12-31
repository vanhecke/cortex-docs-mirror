# Privilege escalation and lateral movement risk due to a publicly exposed AWS Lambda function with administrative permissions
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: LAMBDA_FUNCTION
Clouds: AWS
FID: 60001444
FType: Privilege escalation and lateral movement risk due to a publicly exposed AWS Lambda function with administrative permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-and-lateral-movement-risk-due-to-a-publicly-exposed-aws-lambda-function

## Description

Publicly accessible AWS Lambda functions possessing 'administrator' permissions create a significant security vulnerability. Attackers could exploit this attack path to gain unauthorized access and escalate privileges within the environment. Compromise could occur if an attacker modifies the Lambda function's code or configuration. This allows for arbitrary code execution and potentially complete control over associated resources, leading to data exfiltration, service disruption, and further lateral movement within the AWS environment. Mitigate this risk by immediately restricting public access to the Lambda function. Ensure only authorized identities and services can invoke the function using IAM roles with least privilege access. Regularly review and update permissions to remove unnecessary administrative privileges. To prevent future occurrences, enforce the principle of least privilege for all Lambda functions. Implement robust access controls, regularly scan for publicly exposed functions, and establish a process for prompt remediation of identified vulnerabilities.

## Remediation

[PUBLIC_ACCESS] Remediation steps: Log in to your AWS account Navigate to the Lambda function Under the 'Configuration' tab, select 'Permissions' Under 'Resource-based policy statements' edit the resource policy to only allow required parties to modify the function [PERMISSION] Remediation steps: Log in to the AWS console Navigate to the Lambda Function Find the role used by the Lambda Function Navigate to the IAM service Click on Roles Choose the relevant role Under 'Permissions policies', find the relevant policy according to the alert details and remove the risky actions
