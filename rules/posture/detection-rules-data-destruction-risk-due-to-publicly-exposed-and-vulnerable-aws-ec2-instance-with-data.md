# Data destruction risk due to publicly exposed and vulnerable AWS EC2 instance with data destruction permissions
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001023
FType: Data destruction risk due to publicly exposed and vulnerable AWS EC2 instance with data destruction permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/data-destruction-risk-due-to-publicly-exposed-and-vulnerable-aws-ec2-instance-with-data

## Description

Publicly exposed AWS EC2 instances with critical or high vulnerabilities and 's3:DeleteBucket', 'rds:DeleteDBCluster', 'rds:DeleteDBInstance', 'rds:DeleteDBSnapshot', 'rds:DeleteDBClusterSnapshot', 'rds:DeleteGlobalCluster', 'ec2:DeleteSnapshot', and 'ec2:DeleteVolume' permissions pose a significant data destruction risk. Attackers could exploit this attack path by gaining access to a vulnerable, publicly exposed EC2 instance. They could then leverage these permissions to delete critical data stored in S3 buckets, RDS instances and snapshots, and EC2 volumes, leading to data loss and potential business disruption. Mitigate this risk by immediately revoking unnecessary permissions on the affected EC2 instances. Implement the principle of least privilege, granting only the permissions strictly required for each instance's function. Regularly review and update access control lists to ensure permissions remain appropriate. Restrict public access to EC2 instances. Apply appropriate security groups and network ACLs to limit inbound and outbound traffic. Patch critical and high vulnerabilities on all EC2 instances as soon as possible to eliminate attack vectors.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [PERMISSION] Remediation steps: Log in to the AWS console 2. Navigate to the EC2 instance 3. Find the role used by the EC2 instance 4. Navigate to the IAM service 5. Click on Roles 6. Choose the relevant role 7. Under 'Permissions policies', find the relevant policy according to the alert details and remove the risky actions [VULNERABILITY] Investigate, assess, prioritize, and patch high or critical vulnerabilities 1: Investigate the affected software or package. Understand what the vulnerability is, what it affects, and how it can potentially be exploited. 2: Determine the exploitability of the vulnerability based on your system's configurations and environment. For instance, if the vulnerable software is not currently running or if the package is not in use, it may not be exploitable. 3: Prioritize the vulnerabilities that can be exploited remotely as they pose a higher risk. Once prioritized, apply patches or updates to fix the vulnerabilities. If patches are not immediately available, consider implementing temporary workarounds or mitigations to reduce the risk until a patch is released.
