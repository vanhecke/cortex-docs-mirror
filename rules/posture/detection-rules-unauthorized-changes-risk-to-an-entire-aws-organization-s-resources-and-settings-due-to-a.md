# Unauthorized changes risk to an entire AWS organization's resources and settings due to a publicly exposed AWS EC2 instance with ORG level 'write' permissions
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001006
FType: Unauthorized changes risk to an entire AWS organization's resources and settings due to a publicly exposed AWS EC2 instance with ORG level 'write' permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/unauthorized-changes-risk-to-an-entire-aws-organization-s-resources-and-settings-due-to-a

## Description

Unauthorized modification of an entire AWS organization's resources stems from publicly accessible EC2 instances possessing organization-level 'write' permissions. These permissions enable attackers to make extensive changes across the organization. Attackers exploit publicly exposed EC2 instances to gain unauthorized access. Leveraging 'write' permissions at the organization level, they can modify settings, create new accounts, alter policies, and ultimately compromise the entire organization's infrastructure. This poses a significant risk of data breaches, service disruption, and financial loss. Mitigate this risk by implementing strong access control. Restrict EC2 instance access to only necessary resources using security groups and IAM roles. Employ least privilege principles, granting only the minimum required permissions to EC2 instances and users. Regularly review and update these permissions. Immediately revoke excessive permissions on affected EC2 instances. Enforce the principle of least privilege, and restrict public access to these instances. Implement robust security group rules to control network access, and regularly scan for publicly exposed resources.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [PERMISSION] Remediation steps: Log in to the AWS console Navigate to the EC2 instance Find the role used by the EC2 instance Navigate to the IAM service Click on Roles Choose the relevant role Under 'Permissions policies', find the relevant policy according to the alert details and remove the risky actions
