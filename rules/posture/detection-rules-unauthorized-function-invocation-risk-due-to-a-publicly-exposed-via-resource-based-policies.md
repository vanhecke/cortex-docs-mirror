# Unauthorized function invocation risk due to a publicly exposed (via resource based policies) and unauthenticated AWS Lambda function
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: LAMBDA_FUNCTION
Clouds: AWS
FID: 60001053
FType: Unauthorized function invocation risk due to a publicly exposed (via resource based policies) and unauthenticated AWS Lambda function
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/unauthorized-function-invocation-risk-due-to-a-publicly-exposed-via-resource-based-policies

## Description

Publicly accessible, unauthenticated AWS Lambda functions pose a significant security risk, enabling unauthorized execution and potential data breaches. Malicious actors can directly invoke these functions without authentication, compromising sensitive data or resources. Attackers exploit publicly exposed Lambda functions lacking authentication ('AuthType' set to 'NONE') via their publicly accessible URLs. This grants them unrestricted access to the function's capabilities, potentially leading to data exfiltration, resource manipulation, or further lateral movement within the cloud environment. Mitigate this risk by configuring Lambda function authentication to 'AWS_IAM'. This ensures only authorized IAM roles or users can invoke the function. Remove unnecessary permissions granted to the function, adhering to the principle of least privilege. Immediately revoke public access to the Lambda function by reviewing and modifying its resource-based policies. Implement robust access controls, enforcing strong authentication and authorization for all Lambda functions to prevent unauthorized execution.

## Remediation

[PUBLIC_ACCESS] Remediation steps: Log in to the AWS console Navigate to the AWS Lambda Function service Find resource-based policy of the AWS Lambda Function resource Update the 'Principal' section of the policy to avoid public access [MISCONFIGURATION] Sign in to the AWS console Select the region, from the region drop-down, for which the alert is generated Navigate to AWS Lambda Dashboard Click on the 'Functions' (Left panel) Select the lambda function on which the alert is generated Go to 'Configuration' tab Select 'Function URL' Click on 'Edit' Set 'Auth type' to 'AWS_IAM' Click on 'Save'
