# Credential exposure risk due to a publicly exposed and unauthenticated AWS Lambda function with risky credential exposure permissions
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: LAMBDA_FUNCTION
Clouds: AWS
FID: 60001107
FType: Credential exposure risk due to a publicly exposed and unauthenticated AWS Lambda function with risky credential exposure permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/credential-exposure-risk-due-to-a-publicly-exposed-and-unauthenticated-aws-lambda-function-with

## Description

Publicly accessible AWS Lambda functions without authentication pose a significant credential exposure risk. Attackers can directly invoke these functions, potentially gaining access to sensitive credentials. These unauthenticated Lambda functions, coupled with overly permissive 'chime:createapikey', 'codepipeline:pollforjobs', 'cognito-identity:getopenidtoken', 'cognito-identity:getopenidtokenfordeveloperidentity', 'cognito-identity:getcredentialsforidentity', 'connect:getfederationtoken', 'connect:getfederationtokens', 'ec2:getpassworddata', 'ecr:getauthorizationtoken', 'gamelift:requestuploadcredentials', 'iam:createaccesskey', 'iam:createloginprofile', 'iam:createservicespecificcredential', 'iam:resetservicespecificcredential', 'iam:updateaccesskey', 'lightsail:getinstanceaccessdetails', 'lightsail:getrelationaldatabasemasteruserpassword', 'rds-db:connect', 'redshift:getclustercredentials', 'sso:getrolecredentials', 'mediapackage:rotatechannelcredentials', 'mediapackage:rotateingestendpointcredentials', 'sts:assumerole', 'sts:assumerolewithsaml', 'sts:assumerolewithwebidentity', 'sts:getfederationtoken', and 'sts:getsessiontoken' permissions, create an attack path leading to unauthorized credential access and subsequent lateral movement within the environment. Mitigate this by immediately changing the Lambda function's authentication type to AWS_IAM. This requires all invocations to be authenticated with valid IAM credentials, preventing unauthorized access. Implement least privilege access control, granting only necessary permissions. Restrict public access to the Lambda function. Review and revoke unnecessary permissions. Implement robust monitoring and alerting to detect suspicious activity. Regularly audit Lambda function configurations and permissions to maintain a secure posture.

## Remediation

[PUBLIC_ACCESS] Remediation steps: Log in to the AWS console Navigate to the AWS Lambda Function service Find resource-based policy of the AWS Lambda Function resource Update the 'Principal' section of the policy to avoid public access [PERMISSION] Remediation steps: Log in to the AWS console Navigate to the EC2 instance Find the role used by the EC2 instance Navigate to the IAM service Click on Roles Choose the relevant role Under 'Permissions policies', find the relevant policy according to the alert details and remove the risky actions [MISCONFIGURATION] Sign in to the AWS console Select the region, from the region drop-down, for which the alert is generated Navigate to AWS Lambda Dashboard Click on the 'Functions' (Left panel) Select the lambda function on which the alert is generated Go to 'Configuration' tab Select 'Function URL' Click on 'Edit' Set 'Auth type' to 'AWS_IAM' Click on 'Save'
