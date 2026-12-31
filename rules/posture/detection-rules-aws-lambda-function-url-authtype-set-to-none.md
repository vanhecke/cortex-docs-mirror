# AWS Lambda function URL AuthType set to NONE
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: LAMBDA_FUNCTION
Clouds: AWS
FID: 60000713
FType: AWS Lambda function URL AuthType set to NONE
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1078 (T1078)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-lambda-function-url-authtype-set-to-none

## Description

AWS Lambda functions with 'AuthType' set to 'NONE' pose a significant security risk. Unauthenticated access allows attackers to directly invoke the function without any authorization checks. Lambda Function URLs offer serverless compute, but setting 'AuthType' to 'NONE' disables all authentication mechanisms. This misconfiguration exposes the function to unauthorized invocations from any untrusted IP address, potentially leading to data breaches, resource exhaustion, or malicious code execution. The impact of this misconfiguration includes complete compromise of the function and any resources it accesses. Maintaining strong authentication is critical for preventing unauthorized access and protecting sensitive data. 'AWS_IAM' authentication ensures only authorized IAM users or roles can invoke the function. To mitigate this risk, set the 'AuthType' to 'AWS_IAM' for all Lambda Function URLs. This enforces authentication via IAM roles, ensuring only authorized entities can access and execute the function. Regularly review Lambda function configurations to ensure this setting is correctly implemented.

## Remediation

Manual steps: Lambda Function - This issue identifies AWS Lambda functions that have their function URL's 'AuthType' set to 'NONE'. This means that Lambda does not perform any authentication before invoking the function, making it vulnerable to unauthorized access. It is highly recommended to set 'AuthType' to 'AWS_IAM' to enforce authentication via AWS IAM: Navigate to the Lambda Function: Sign in to the AWS console. Select the region where the Lambda function is located. Navigate to the AWS Lambda Dashboard. Click on 'Functions' (left panel). Select the Lambda function that needs to be secured. Configure Function URL: Go to the 'Configuration' tab. Select 'Function URL'. Click on 'Edit'. Set AuthType to AWS_IAM: Set 'Auth type' to 'AWS_IAM'. Click on 'Save'. Note: Carefully review and test the changes before implementing them in a production environment. Setting 'AuthType' to 'AWS_IAM' will require users to have appropriate IAM permissions to invoke the function. CLI code: Lambda Function - This command updates the Lambda function URL configuration to set the AuthType to AWS_IAM, which requires authentication via AWS IAM before invoking the function: aws lambda update-function-url-config --function-name ${entity} --auth-type AWS_IAM --region ${entity} Terraform code: Lambda Function - This Terraform code will remediate the policy violation "AWS Lambda function URL AuthType set to NONE" by updating the existing Lambda function URLs to use AWS_IAM authentication: resource "aws_lambda_function_url" "lambda_function_url" { # This block defines the Lambda function URL resource. # It will be updated to use AWS_IAM authentication. function_name = "your_lambda_function_name" # Replace with the actual Lambda function name. authorization_type = "AWS_IAM" # Set the authorization type to AWS_IAM. }
