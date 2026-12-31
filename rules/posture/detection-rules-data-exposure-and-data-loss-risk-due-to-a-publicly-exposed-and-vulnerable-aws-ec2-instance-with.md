# Data exposure and data loss risk due to a publicly exposed and vulnerable AWS EC2 instance with permissions over sensitive S3 configuration
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001116
FType: Data exposure and data loss risk due to a publicly exposed and vulnerable AWS EC2 instance with permissions over sensitive S3 configuration
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/data-exposure-and-data-loss-risk-due-to-a-publicly-exposed-and-vulnerable-aws-ec2-instance-with

## Description

Publicly exposed and vulnerable AWS EC2 instances with permissions to modify sensitive S3 configurations pose a significant data exposure and loss risk. Attackers can exploit publicly accessible vulnerabilities on these EC2 instances to gain unauthorized access. They could then leverage the granted 's3:PutObjectRetention', 's3:PutLifecycleConfiguration', 's3:PutBucketPolicy', and 's3:PutBucketVersioning' permissions to alter S3 bucket settings, potentially leading to data breaches or complete data loss. Mitigate this risk by immediately restricting public access to the EC2 instance. Implement least privilege access controls, granting only necessary permissions to the EC2 instance for interacting with S3. Address all critical and high vulnerabilities identified on the EC2 instance promptly. To prevent future occurrences, regularly review and audit EC2 instance configurations and associated S3 permissions. Implement strong security group rules, and utilize vulnerability scanning tools for proactive identification and remediation of security flaws.

## Remediation

[shared B0257]
