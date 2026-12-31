# AWS IAM policy attached to AWS Lambda execution role is overly permissive
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_POLICY
Clouds: AWS
FID: 60000684
FType: AWS IAM policy attached to AWS Lambda execution role is overly permissive
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-iam-policy-attached-to-aws-lambda-execution-role-is-overly-permissive

## Description

Overly permissive IAM policies attached to AWS Lambda execution roles allow unauthorized access and potential account compromise. Lambda functions with excessive permissions can be exploited for lateral movement within the AWS account, leading to data breaches or complete account takeover. AWS Lambda functions execute code and require specific IAM permissions. An overly permissive policy grants unnecessary access to resources, increasing the attack surface. A compromised Lambda function with broad permissions could access sensitive data, modify infrastructure, or escalate privileges. This misconfiguration exposes the entire AWS environment to significant risk. The impact of this misconfiguration includes data breaches, unauthorized resource access, and account takeover. Maintaining the principle of least privilege ensures that only the minimum necessary permissions are granted to Lambda functions, thus minimizing the impact of a compromise. Restricting access limits the potential damage from a successful attack. To mitigate this, implement the principle of least privilege. Review and refine IAM policies attached to Lambda execution roles, ensuring only necessary permissions are granted. Regularly audit and update these policies to remove obsolete permissions. Use AWS managed policies whenever possible and avoid using wildcard characters in resource-based policies.

## Remediation

Manual steps: AWS IAM Policy - Manual remediation steps: Login to the AWS Management Console and navigate to the 'IAM' service. In the navigation panel, click on 'Roles', then locate and select the identified Lambda execution role (the role whose ARN matched the Lambda function's Role). Under the 'Permissions' tab, review the list of 'Permissions policies' and identify the offending attached policy (the PolicyName reported by the rule) that grants wildcard Action on wildcard Resource without any Condition. Click on the identified policy name to open it, then click 'Edit' (for a customer-managed policy) to open the policy editor in JSON view. Locate the overly permissive statement and replace the wildcard permissions with the least-privilege set required by the Lambda function. Specifically: replace "Action": "" (or any service: wildcard action) with the explicit list of API actions the function actually needs, and replace "Resource": "*" with the specific ARNs of the resources the function must access. Optionally add a Condition block to further scope access. Click 'Next' and then 'Save changes' to apply the refined policy. Verify the change: confirm the attached policy no longer contains an Allow statement combining Action = /: with Resource = * and no Condition.
