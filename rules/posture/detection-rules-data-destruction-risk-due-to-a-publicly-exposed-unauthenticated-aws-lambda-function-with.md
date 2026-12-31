# Data destruction risk due to a publicly exposed unauthenticated AWS Lambda function with unrestricted data destruction permissions
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: LAMBDA_FUNCTION
Clouds: AWS
FID: 60001050
FType: Data destruction risk due to a publicly exposed unauthenticated AWS Lambda function with unrestricted data destruction permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/data-destruction-risk-due-to-a-publicly-exposed-unauthenticated-aws-lambda-function-with

## Description

Publicly exposed, unauthenticated AWS Lambda functions with excessive permissions ('s3:DeleteBucket', 'rds:DeleteDBCluster', 'rds:DeleteDBInstance', 'rds:DeleteDBSnapshot', 'rds:DeleteDBClusterSnapshot', 'rds:DeleteGlobalCluster', 'ec2:DeleteSnapshot', 'ec2:DeleteVolume') pose a significant data destruction risk. Attackers could exploit this attack path by directly invoking the Lambda function via its publicly accessible URL. This allows them to execute commands with the granted permissions, potentially deleting critical data stored in S3 buckets, RDS databases, and EC2 instances, resulting in data loss and service disruption. Mitigation involves configuring the Lambda function's authentication to 'AWS_IAM'. This ensures that only authorized users with appropriate IAM roles can invoke the function. Furthermore, implement the principle of least privilege, granting only the minimum necessary permissions to the Lambda function's execution role. Immediately remediate by configuring the Lambda function's authentication type to 'AWS_IAM' and reviewing/removing unnecessary permissions. Implement robust access control and regularly review Lambda function configurations to prevent future misconfigurations.

## Remediation

[PUBLIC_ACCESS] Remediation steps: Log in to the AWS console Navigate to the AWS Lambda Function service Find resource-based policy of the AWS Lambda Function resource Update the 'Principal' section of the policy to avoid public access [MISCONFIGURATION] Sign in to the AWS console Select the region, from the region drop-down, for which the alert is generated Navigate to AWS Lambda Dashboard Click on the 'Functions' (Left panel) Select the lambda function on which the alert is generated Go to 'Configuration' tab Select 'Function URL' Click on 'Edit' Set 'Auth type' to 'AWS_IAM' Click on 'Save' [PERMISSION] Remediation steps: Log in to the AWS console 2. Navigate to the EC2 instance 3. Find the role used by the EC2 instance 4. Navigate to the IAM service 5. Click on Roles 6. Choose the relevant role 7. Under 'Permissions policies', find the relevant policy according to the alert details and remove the risky actions
