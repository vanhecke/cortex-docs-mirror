# Unauthorized access or account actions risk due to a publicly exposed and vulnerable AWS EC2 instance with sensitive IAM 'write' permissions
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001026
FType: Unauthorized access or account actions risk due to a publicly exposed and vulnerable AWS EC2 instance with sensitive IAM 'write' permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/unauthorized-access-or-account-actions-risk-due-to-a-publicly-exposed-and-vulnerable-aws-ec2

## Description

Publicly accessible AWS EC2 instances with 'write' permissions in their IAM roles pose a significant security risk. Malicious actors could exploit vulnerabilities to gain unauthorized access and perform actions like creating new users, roles, or modifying existing ones. Attackers might leverage known vulnerabilities in the exposed EC2 instance to gain initial access. With 'write' permissions such as 'iam:CreateRole' or 'iam:CreateUser', they could escalate privileges, compromise sensitive data, and potentially take control of the entire cloud environment. This poses risks to data confidentiality, integrity, and availability. Mitigate this risk by immediately removing public access to the vulnerable EC2 instance. Restrict IAM roles attached to the instance to only necessary permissions, following the principle of least privilege. Regularly scan for vulnerabilities and apply patches promptly. Implement robust security controls, including network segmentation and intrusion detection systems. Review and minimize IAM permissions assigned to EC2 instances. Prioritize remediation of critical and high vulnerabilities identified in vulnerability scans.

## Remediation

[shared B0257]
