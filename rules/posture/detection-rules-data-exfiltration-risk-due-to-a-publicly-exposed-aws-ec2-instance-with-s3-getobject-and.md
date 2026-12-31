# Data exfiltration risk due to a publicly exposed AWS EC2 instance with s3:GetObject and s3:ListBucket permissions and not configured to use Metadata Service v2 (IMDSv2)
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001005
FType: Data exfiltration risk due to a publicly exposed AWS EC2 instance with s3:GetObject and s3:ListBucket permissions and not configured to use Metadata Service v2 (IMDSv2)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/data-exfiltration-risk-due-to-a-publicly-exposed-aws-ec2-instance-with-s3-getobject-and

## Description

Publicly accessible AWS EC2 instances possessing 's3:GetObject' and 's3:ListBucket' permissions, coupled with reliance on Instance Metadata Service v1 (IMDSv1), pose a significant data exfiltration risk. Attackers could exploit this attack path to gain unauthorized access to sensitive data stored in S3 buckets. Compromise occurs when attackers leverage publicly exposed EC2 instances to retrieve temporary security credentials via the vulnerable IMDSv1 endpoint. These credentials grant access to associated S3 buckets, enabling data exfiltration. This exposes sensitive information stored within the S3 buckets, leading to potential data breaches and regulatory non-compliance. Mitigation involves enforcing IMDSv2 for all EC2 instances. IMDSv2 enhances security by requiring secure communication and restricting access to instance metadata. Restricting public access to EC2 instances further strengthens this security posture. These measures collectively reduce the attack surface and limit unauthorized access to sensitive data. Immediately disable public access to affected EC2 instances. Transition all instances to IMDSv2 and regularly review and revoke unnecessary permissions. Implement strong access controls and regularly audit S3 bucket permissions.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [PERMISSION] Remediation steps: Log in to the AWS console Navigate to the EC2 instance Find the role used by the EC2 instance Navigate to the IAM service Click on Roles Choose the relevant role Under 'Permissions policies', find the relevant policy according to the alert details and remove the risky actions' [MISCONFIGURATION] Log in to the AWS Console In the console, select the specific region from the region drop-down on the top right corner, for which the alert is generated. Refer 'Configure instance metadata options for existing instances' section from follwoing URL https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html NOTE: Make a precaution before you enforce the use of IMDSv2, as applications or agents that use IMDSv1 for instance metadata access will break.
