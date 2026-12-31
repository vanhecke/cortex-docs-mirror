# Unauthorized function invocation risk due to a publicly exposed and unauthenticated AWS Lambda Function with insecure CORS permissions
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: LAMBDA_FUNCTION
Clouds: AWS
FID: 60001131
FType: Unauthorized function invocation risk due to a publicly exposed and unauthenticated AWS Lambda Function with insecure CORS permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/unauthorized-function-invocation-risk-due-to-a-publicly-exposed-and-unauthenticated-aws-lambda

## Description

Publicly accessible AWS Lambda functions with 'NONE' authentication and permissive CORS configurations pose a significant security risk. Malicious actors can directly invoke these functions without authentication, potentially leading to data breaches or unauthorized resource manipulation. Attackers exploit publicly exposed Lambda functions by sending HTTP requests to their invocation URLs. Lack of authentication bypasses security checks, while overly permissive CORS settings ('*' origin) allow requests from any website. This enables unauthorized access, data exfiltration, and potential cross-site scripting attacks, compromising the confidentiality and integrity of your cloud resources. Mitigate this risk by configuring Lambda functions with appropriate authentication. Use 'AWS_IAM' authentication to require valid AWS credentials for invocation. Restrict CORS configurations to only explicitly allowed origins and HTTP methods, preventing requests from untrusted sources. Immediately revoke public access to affected Lambda functions. Configure IAM roles with least privilege, limiting permissions only to necessary resources. Implement stringent CORS policies, specifying allowed origins and methods. Regularly review and update Lambda function permissions and configurations.

## Remediation

[PUBLIC_ACCESS] Remediation steps: Log in to the AWS console Navigate to the AWS Lambda Function service Find resource-based policy of the AWS Lambda Function resource Update the 'Principal' section of the policy to avoid public access [MISCONFIGURATION] Sign in to the AWS console Select the region, from the region drop-down, for which the alert is generated Navigate to AWS Lambda Dashboard Click on the 'Functions' (Left panel) Select the lambda function on which the alert is generated Go to 'Configuration' tab Select 'Function URL' Click on 'Edit' Set 'Auth type' to 'AWS_IAM' Click on 'Save' [MISCONFIGURATION] To properly configure CORS permissions, refer the following URL: https://docs.aws.amazon.com/lambda/latest/dg/API_Cors.html
