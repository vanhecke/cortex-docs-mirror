# Security group tampering risk due to a publicly exposed and vulnerable AWS EC2 instance with 'write' permission over security groups
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001117
FType: Security group tampering risk due to a publicly exposed and vulnerable AWS EC2 instance with 'write' permission over security groups
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/security-group-tampering-risk-due-to-a-publicly-exposed-and-vulnerable-aws-ec2-instance-with

## Description

Publicly exposed AWS EC2 instances with critical or high vulnerabilities and 'write' permissions to security groups represent a significant security risk. Attackers can exploit these vulnerabilities to gain unauthorized access to the EC2 instance. With 'write' access to security groups, they can then modify rules, potentially granting themselves broader access to other AWS resources like RDS, Redshift, or other EC2 instances. This could lead to data breaches and complete compromise of the AWS environment. Mitigate this risk by immediately patching all critical and high vulnerabilities on the affected EC2 instances. Restrict network access to these instances, removing public exposure. Implement the principle of least privilege; only grant the EC2 instance the minimum necessary 'write' permissions to security groups. Regularly review and audit security group configurations. To prevent future occurrences, enforce strong security group management practices. Regularly scan for vulnerabilities and promptly remediate them. Implement robust access control mechanisms, and regularly review and audit all assigned permissions. Immediately revoke unnecessary 'write' permissions on security groups.

## Remediation

[shared B0257]
