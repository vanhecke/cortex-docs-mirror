# Cloud Logging tampering risk due to a publicly exposed and vulnerable AWS EC2 instance with risky Defense Evasion permissions
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001112
FType: Cloud Logging tampering risk due to a publicly exposed and vulnerable AWS EC2 instance with risky Defense Evasion permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/cloud-logging-tampering-risk-due-to-a-publicly-exposed-and-vulnerable-aws-ec2-instance-with

## Description

Publicly exposed, vulnerable AWS EC2 instances with 'cloudtrail:DeleteTrail', 'cloudtrail:PutEventSelectors', 'cloudtrail:StopLogging', 'ec2:DeleteFlowLogs', 's3:PutBucketLogging', 'logs:DeleteLogStream', 'logs:DeleteLogGroup', 'waf:DeleteLoggingConfiguration', and 'waf:PutLoggingConfiguration' permissions pose a significant risk of Cloud Logging tampering. Attackers could exploit this attack path by leveraging the public exposure to gain initial access to the vulnerable EC2 instance. With these permissions, they can delete or modify crucial logs, hindering security monitoring, incident response, and forensic analysis. This compromises the organization's ability to detect and respond to malicious activity effectively. Mitigate this risk by immediately patching all critical and high vulnerabilities on the EC2 instance. Restrict network access to the instance, removing public exposure. This prevents unauthorized access and limits the attack surface. Regularly review and minimize assigned permissions, adhering to the principle of least privilege. To break the attack chain, promptly remediate all identified vulnerabilities. Enforce least privilege by removing unnecessary permissions from the EC2 instance. Implement robust network security controls to prevent unauthorized access to the instance. Continuously monitor security logs for suspicious activity.

## Remediation

[shared B0253]
