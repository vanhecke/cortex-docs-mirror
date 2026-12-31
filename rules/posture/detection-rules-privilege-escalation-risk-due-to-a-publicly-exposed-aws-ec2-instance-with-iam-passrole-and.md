# Privilege escalation risk due to a publicly exposed AWS EC2 instance with iam:PassRole and ec2:RunInstances permissions
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001007
FType: Privilege escalation risk due to a publicly exposed AWS EC2 instance with iam:PassRole and ec2:RunInstances permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-risk-due-to-a-publicly-exposed-aws-ec2-instance-with-iam-passrole-and

## Description

Unrestricted 'iam:PassRole' and 'ec2:RunInstances' permissions on a publicly accessible AWS EC2 instance create a significant privilege escalation vulnerability. Attackers could exploit this by gaining access to the instance, leveraging these permissions to assume other roles and launch new instances with elevated privileges. This allows them to compromise other resources within the account. Compromised instances can be used to execute malicious code, exfiltrating sensitive data or initiating further attacks. The 'iam:PassRole' permission enables attackers to assume roles with broader access, potentially granting complete control over the account. 'ec2:RunInstances' allows them to spawn new instances, expanding their attack surface. Mitigate this risk by immediately removing unnecessary permissions from the EC2 instance's IAM role. Implement the principle of least privilege, granting only the permissions absolutely required for the instance's functionality. Regularly review and update IAM permissions. Restrict public access to EC2 instances whenever possible; use security groups and network ACLs to control access. To prevent future occurrences, enforce a strong least privilege policy. Regularly audit IAM roles and permissions attached to EC2 instances. Implement automated security monitoring and alerting for unauthorized access attempts and permission changes. Employ robust security group configurations to minimize the attack surface.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [PERMISSION] Do not use wildcards in a policy's statement Resource element with these permissions, as it creates a risk of Privilege Escalation. If identity requires the use of these permissions to pass a role to an EC2 instance, make sure the policy is scoped to only the resources needed. The same granular logic can be applied with EC2 as the following example using the lambda function. https://aws.amazon.com/premiumsupport/knowledge-center/granular-access-lambda/ Remediation steps: Log in to the AWS console Navigate to the EC2 instance Find the role used by the EC2 instance Navigate to the IAM service Click on Roles Choose the relevant role Under 'Permissions policies', find the relevant policy according to the alert details and remove the risky actions
