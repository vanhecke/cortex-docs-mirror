# IAM based lateral movement risk due to a publicly exposed and vulnerable AWS EC2 instance with permissions to create new IAM identities (User, Group or Role)
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001030
FType: IAM based lateral movement risk due to a publicly exposed and vulnerable AWS EC2 instance with permissions to create new IAM identities (User, Group or Role)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/iam-based-lateral-movement-risk-due-to-a-publicly-exposed-and-vulnerable-aws-ec2-instance-with

## Description

Unsecured AWS EC2 instances with permissions to create IAM entities pose a significant lateral movement risk. Malicious actors exploiting public vulnerabilities on these instances could gain unauthorized access. Attackers might leverage known exploits to compromise a publicly accessible and vulnerable EC2 instance. Successful exploitation, coupled with the instance's 'iam:CreateUser', 'iam:CreateRole', 'iam:CreateGroup', 'iam:AttachUserPolicy', 'iam:AttachRolePolicy', and 'iam:AttachGroupPolicy' permissions, enables creation of new IAM users, roles, or groups, facilitating lateral movement within the AWS environment. This expands the attacker's control and increases the potential impact of the breach. Mitigate this risk by implementing least privilege access. Only grant EC2 instances the minimum necessary permissions. Regularly review and remove unnecessary IAM permissions assigned to EC2 instances. Address all reported vulnerabilities promptly, and ensure EC2 instances are not publicly accessible unless absolutely required. Immediately revoke excessive IAM permissions from compromised EC2 instances. Implement security best practices, including regular vulnerability scanning and patching, and enforce strict network security rules to prevent public access to sensitive resources. Prioritize least privilege and regular security audits.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [PERMISSION] Remediation steps: Log in to the AWS console 2. Navigate to the EC2 instance 3. Find the role used by the EC2 instance 4. Navigate to the IAM service 5. Click on Roles 6. Choose the relevant role 7. Under 'Permissions policies', find the relevant policy according to the alert details and remove the risky actions [VULNERABILITY] Investigate, assess, prioritize, and patch high or critical vulnerabilities 1: Investigate the affected software or package. Understand what the vulnerability is, what it affects, and how it can potentially be exploited. 2: Determine the exploitability of the vulnerability based on your system's configurations and environment. For instance, if the vulnerable software is not currently running or if the package is not in use, it may not be exploitable. 3: Prioritize the vulnerabilities that can be exploited remotely as they pose a higher risk. Once prioritized, apply patches or updates to fix the vulnerabilities. If patches are not immediately available, consider implementing temporary workarounds or mitigations to reduce the risk until a patch is released.
