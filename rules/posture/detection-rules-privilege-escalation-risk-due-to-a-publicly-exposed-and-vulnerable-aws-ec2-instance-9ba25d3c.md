# Privilege escalation risk due to a publicly exposed and vulnerable AWS EC2 instance with privilege escalation permissions
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001025
FType: Privilege escalation risk due to a publicly exposed and vulnerable AWS EC2 instance with privilege escalation permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-risk-due-to-a-publicly-exposed-and-vulnerable-aws-ec2-instance-9ba25d3c

## Description

Publicly exposed, vulnerable AWS EC2 instances with 'iam:CreatePolicy', 'iam:CreatePolicyVersion', 'iam:SetDefaultPolicyVersion', 'iam:PassRole', 'iam:CreateAccessKey', 'iam:CreateLoginProfile', 'iam:UpdateLoginProfile', 'iam:AttachUserPolicy', 'iam:AttachGroupPolicy', 'iam:AttachRolePolicy', 'iam:PutUserPolicy', 'iam:PutGroupPolicy', 'iam:PutRolePolicy', 'iam:AddUserToGroup', and 'iam:UpdateAssumeRolePolicy' permissions pose a significant privilege escalation risk. Attackers can exploit publicly accessible vulnerabilities to gain initial access to these EC2 instances. Possessing these IAM permissions allows them to elevate their privileges, potentially gaining control of the entire AWS account. This could lead to data breaches, service disruptions, and unauthorized resource modifications. Mitigate this risk by immediately removing unnecessary IAM permissions from the EC2 instance roles. Apply the principle of least privilege, granting only the permissions absolutely required for the instance's function. Regularly review and update IAM permissions to reflect changing needs. Restrict public access to EC2 instances. Implement robust security measures such as network segmentation, intrusion detection, and vulnerability scanning. Patch all known vulnerabilities promptly to prevent exploitation.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [PERMISSION] Remediation steps: Log in to the AWS console 2. Navigate to the EC2 instance 3. Find the role used by the EC2 instance 4. Navigate to the IAM service 5. Click on Roles 6. Choose the relevant role 7. Under 'Permissions policies', find the relevant policy according to the alert details and remove the risky actions [VULNERABILITY] Investigate, assess, prioritize, and patch high or critical vulnerabilities 1: Investigate the affected software or package. Understand what the vulnerability is, what it affects, and how it can potentially be exploited. 2: Determine the exploitability of the vulnerability based on your system's configurations and environment. For instance, if the vulnerable software is not currently running or if the package is not in use, it may not be exploitable. 3: Prioritize the vulnerabilities that can be exploited remotely as they pose a higher risk. Once prioritized, apply patches or updates to fix the vulnerabilities. If patches are not immediately available, consider implementing temporary workarounds or mitigations to reduce the risk until a patch is released.
