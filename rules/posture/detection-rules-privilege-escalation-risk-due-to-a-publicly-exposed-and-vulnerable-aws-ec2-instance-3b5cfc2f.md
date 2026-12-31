# Privilege escalation risk due to a publicly exposed and vulnerable AWS EC2 instance with iam:PassRole and Data Pipeline permissions
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001070
FType: Privilege escalation risk due to a publicly exposed and vulnerable AWS EC2 instance with iam:PassRole and Data Pipeline permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-risk-due-to-a-publicly-exposed-and-vulnerable-aws-ec2-instance-3b5cfc2f

## Description

Publicly exposed, vulnerable AWS EC2 instances possessing 'iam:PassRole' and Data Pipeline permissions ('datapipeline:ActivatePipeline', 'datapipeline:CreatePipeline', 'datapipeline:PutPipelineDefinition') present a significant privilege escalation risk. Attackers exploiting a vulnerability on a publicly accessible EC2 instance could gain initial access. Subsequently, using 'iam:PassRole', they might create a new Data Pipeline, assuming a more privileged role. This allows lateral movement and unauthorized actions within the cloud account. Mitigate this risk by immediately patching all critical and high vulnerabilities on EC2 instances. Restrict public access to these instances. Implement least privilege; review and remove unnecessary 'iam:PassRole' and Data Pipeline permissions from the EC2 instance's IAM role. To prevent future occurrences, regularly scan for vulnerabilities and enforce strict access control. Regularly review and minimize permissions granted to all EC2 instances. Implement a robust security information and event management (SIEM) system for threat detection and response.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [PERMISSION] Remediation for a user: Log in to the AWS console Navigate to the IAM service Click on Users Choose the relevant user Under 'Permissions policies', find the relevant policy according to the alert details and remove the risky actions Remediation for a Compute instance/Okta user that assumes a role: Log in to the AWS console Navigate to the compute service (For example, AWS EC2, AWS Lambda, or AWS ECS) or login to the Okta console Find the role used by the compute instance/Okta user Navigate to the IAM service Click on Roles Choose the relevant role Under 'Permissions policies', find the relevant policy according to the alert details and remove the risky actions Remediation for a Resource-based Policy: Log in to the AWS console Navigate to the relevant service (For example, AWS S3) Find resource-based policy of the resource Remove the risky actions according to the alert details [VULNERABILITY] Investigate, assess, prioritize, and patch high or critical vulnerabilities 1: Investigate the affected software or package. Understand what the vulnerability is, what it affects, and how it can potentially be exploited. 2: Determine the exploitability of the vulnerability based on your system's configurations and environment. For instance, if the vulnerable software is not currently running or if the package is not in use, it may not be exploitable. 3: Prioritize the vulnerabilities that can be exploited remotely as they pose a higher risk. Once prioritized, apply patches or updates to fix the vulnerabilities. If patches are not immediately available, consider implementing temporary workarounds or mitigations to reduce the risk until a patch is released.
