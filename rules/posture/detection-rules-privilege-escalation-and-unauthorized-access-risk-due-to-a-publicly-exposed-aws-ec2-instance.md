# Privilege escalation and unauthorized access risk due to a publicly exposed AWS EC2 instance with iam:Passrole, lambda:CreateFunction and lambda:InvokeFunction permissions
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001011
FType: Privilege escalation and unauthorized access risk due to a publicly exposed AWS EC2 instance with iam:Passrole, lambda:CreateFunction and lambda:InvokeFunction permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-and-unauthorized-access-risk-due-to-a-publicly-exposed-aws-ec2-instance

## Description

Publicly exposed AWS EC2 instances with 'iam:PassRole', 'lambda:CreateFunction', and 'lambda:InvokeFunction' permissions create a significant risk of privilege escalation and unauthorized access. Attackers could exploit this attack path by gaining access to a publicly exposed EC2 instance. These permissions allow an attacker to assume roles, create and invoke Lambda functions, potentially leading to complete compromise of the cloud environment and data exfiltration. Mitigation involves immediately restricting public access to the EC2 instance. This prevents unauthorized initial access. A thorough review and removal of unnecessary permissions, implementing the principle of least privilege, is crucial to limit the impact of a potential compromise. To break the attack chain, revoke the excessive permissions ('iam:PassRole', 'lambda:CreateFunction', 'lambda:InvokeFunction') from the EC2 instance. Simultaneously, enforce security group rules to block all inbound traffic except for strictly necessary connections.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [PERMISSION] Do not use wildcards in a policy's statement Resource element with these permissions, as it creates a risk of Privilege Escalation. If identity requires the use of these permissions to pass a role to a Lambda function, make sure the policy is scoped to only the resources needed. See the following example: https://aws.amazon.com/premiumsupport/knowledge-center/granular-access-lambda/ Remediation steps: Log in to the AWS console Navigate to the Lambda Function Find the role used by the Lambda Function Navigate to the IAM service Click on Roles Choose the relevant role Under 'Permissions policies', find the relevant policy according to the alert details and remove the risky actions'
