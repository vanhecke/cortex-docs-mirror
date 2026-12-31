# Privilege escalation and unauthorised access risk due to a publicly exposed and unauthenticated AWS Lambda with administrative permissions
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: LAMBDA_FUNCTION
Clouds: AWS
FID: 60001445
FType: Privilege escalation and unauthorised access risk due to a publicly exposed and unauthenticated AWS Lambda with administrative permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-and-unauthorised-access-risk-due-to-a-publicly-exposed-and-unauthenticated

## Description

Unauthenticated AWS Lambda functions with 'administrator' permissions pose a significant security risk, enabling attackers to gain unauthorized access and escalate privileges within the cloud environment. Attackers can exploit publicly accessible Lambda functions lacking authentication ('AuthType' set to 'NONE'). Successful exploitation grants them execution privileges, potentially leading to data breaches, resource hijacking, and complete account compromise if administrative permissions are assigned. This exposes the entire cloud environment to malicious activity. Mitigation involves configuring Lambda function authentication to 'AWS_IAM'. This ensures only authorized IAM users and roles can invoke the function. Remove unnecessary 'administrator' permissions, adhering to the principle of least privilege. Regularly review and update Lambda function permissions. Immediately disable public access to the vulnerable Lambda function. Implement strong authentication and authorization mechanisms. Enforce least privilege by granting only necessary permissions. Regularly audit Lambda function configurations and permissions.

## Remediation

[PUBLIC_ACCESS] Remediation steps: Log in to the AWS console Navigate to the AWS Lambda Function service Find resource-based policy of the AWS Lambda Function resource Under 'Resource-based policy statements' edit the resource policy to only allow required parties to modify and invoke the function [Misconfiguration] Remediation steps: Sign in to the AWS console Select the region, from the region drop-down, for which the alert is generated Navigate to AWS Lambda Dashboard Click on the 'Functions' (Left panel) Select the lambda function on which the alert is generated Go to 'Configuration' tab Select 'Function URL' Click on 'Edit' Set 'Auth type' to 'AWS_IAM' Click on 'Save' [PERMISSION] Remediation steps: Log in to the AWS console Navigate to the Lambda Function Find the role used by the Lambda Function Navigate to the IAM service Click on Roles Choose the relevant role Under 'Permissions policies', find the relevant policy according to the alert details and remove the risky actions
