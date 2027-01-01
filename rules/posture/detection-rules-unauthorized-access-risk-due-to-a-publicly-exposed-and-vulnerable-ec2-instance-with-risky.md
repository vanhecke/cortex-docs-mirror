# Unauthorized access risk due to a publicly exposed and vulnerable EC2 instance with risky Secrets Manager permissions
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001105
FType: Unauthorized access risk due to a publicly exposed and vulnerable EC2 instance with risky Secrets Manager permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/unauthorized-access-risk-due-to-a-publicly-exposed-and-vulnerable-ec2-instance-with-risky

## Description

Publicly exposed and vulnerable EC2 instances with 'secretsmanager:GetSecretValue' and 'kms:Decrypt' permissions pose a significant security risk. Malicious actors could exploit vulnerabilities to gain unauthorized access, then leverage these permissions to retrieve sensitive secrets stored in Secrets Manager. This compromises sensitive data and potentially enables further lateral movement within the environment. Attackers might scan for publicly accessible EC2 instances, identify known vulnerabilities, and exploit them for initial access. Successful exploitation grants access to the instance and allows the attacker to use the granted permissions to decrypt secrets, potentially leading to data breaches, identity theft, and service disruption. Mitigate this risk by immediately revoking unnecessary 'secretsmanager:GetSecretValue' and 'kms:Decrypt' permissions from the EC2 instance's IAM role. Implement least privilege access control, granting only the permissions absolutely required for the instance's functionality. Regularly scan for vulnerabilities and promptly patch identified weaknesses. Restrict public access to EC2 instances. Ensure all instances are configured with appropriate security groups and network ACLs, limiting inbound and outbound traffic to only essential connections. Immediately investigate and remediate any publicly exposed instances.

## Remediation

[shared B0253]
