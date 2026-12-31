# Security Services tampering risk due to a publicly exposed and vulnerable AWS EC2 instance with risky Defense Evasion permissions
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001113
FType: Security Services tampering risk due to a publicly exposed and vulnerable AWS EC2 instance with risky Defense Evasion permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/security-services-tampering-risk-due-to-a-publicly-exposed-and-vulnerable-aws-ec2-instance-with

## Description

Publicly exposed, vulnerable AWS EC2 instances with 'guardduty', 'shield', 'detective', 'inspector', 'cloudwach' and 'config' permissions enabling defense evasion pose a significant security risk. Attackers could exploit this attack path by leveraging publicly accessible vulnerabilities to gain initial access to the EC2 instance. Possessing these permissions, attackers can then disable or modify crucial security services like GuardDuty, Shield, and CloudWatch, hindering threat detection and response capabilities. This compromises the organization's security posture and compliance. Mitigate this risk by immediately patching identified vulnerabilities on all exposed EC2 instances. Restricting network access to only necessary sources significantly reduces the attack surface. Regularly reviewing and minimizing assigned permissions to the principle of least privilege is crucial for enhanced security. To break the attack chain, immediately revoke unnecessary 'guardduty', 'shield', 'detective', 'inspector', 'cloudwach' and 'config' permissions from the affected EC2 instance. Implement robust vulnerability management practices and regularly scan for and remediate security flaws. Restrict public access to EC2 instances whenever possible.

## Remediation

[shared B0257]
