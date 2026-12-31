# AWS Lambda execution role having overly permissive inline policy
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_ROLE
Clouds: AWS
FID: 60000685
FType: AWS Lambda execution role having overly permissive inline policy
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-lambda-execution-role-having-overly-permissive-inline-policy

## Description

Overly permissive inline policies attached to AWS Lambda function execution roles create a significant security risk. These misconfigurations allow compromised Lambda functions to gain excessive privileges, potentially enabling lateral movement within the AWS account and privilege escalation. AWS Lambda functions execute code in response to events. An inline policy directly embedded within the function's execution role dictates its permissions. If this policy grants excessive access, such as full control over sensitive resources like S3 buckets or databases, a successful attack on the Lambda function could grant attackers control over those resources. This expands the attack surface and increases the potential impact of a compromise. The impact of this misconfiguration can be severe, leading to data breaches, unauthorized resource modification, or complete account takeover. Maintaining the principle of least privilege—granting only the necessary permissions—significantly reduces the blast radius of a potential compromise. Restricting permissions to the bare minimum needed for the Lambda function to operate properly limits the damage an attacker can inflict. To mitigate this risk, implement least privilege access. Instead of using inline policies, use managed policies or IAM roles that define granular permissions. Regularly review and update Lambda function execution roles to ensure they only possess the necessary permissions. Implement robust monitoring and logging to detect unusual activity.

## Remediation

Refer to the following URL to give fine-grained and restrictive permissions to IAM Role Inline Policy: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage-edit.html#edit-inline-policy-console
