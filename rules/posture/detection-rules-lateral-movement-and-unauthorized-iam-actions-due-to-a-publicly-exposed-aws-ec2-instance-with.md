# Lateral movement and unauthorized IAM actions due to a publicly exposed AWS EC2 instance with IAM management access level permissions
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001010
FType: Lateral movement and unauthorized IAM actions due to a publicly exposed AWS EC2 instance with IAM management access level permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/lateral-movement-and-unauthorized-iam-actions-due-to-a-publicly-exposed-aws-ec2-instance-with

## Description

Publicly exposed AWS EC2 instances with management access level permissions enable attackers to escalate privileges and move laterally within the cloud environment. Attackers can exploit publicly accessible EC2 instances possessing excessive IAM permissions, such as 'iam:CreateRole' or 'iam:AttachRolePolicy'. This allows them to create new roles, attach policies, and ultimately gain control of other resources. Compromised instances become launching points for further attacks within the account. Mitigate this risk by implementing security group rules that restrict inbound traffic to only necessary ports and sources. Regularly review and minimize IAM permissions assigned to EC2 instances, adhering to the principle of least privilege. Employ robust intrusion detection systems to identify and respond to unauthorized access attempts. Immediately revoke excessive IAM permissions from affected EC2 instances. Restrict public access to these instances by configuring appropriate security groups and network ACLs. Regularly audit IAM permissions to prevent future exposures.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [PERMISSION] Remediation steps: Log in to the AWS console Navigate to the EC2 instance Find the role used by the EC2 instance Navigate to the IAM service Click on Roles Choose the relevant role Under 'Permissions policies', find the relevant policy according to the alert details and remove the risky actions
