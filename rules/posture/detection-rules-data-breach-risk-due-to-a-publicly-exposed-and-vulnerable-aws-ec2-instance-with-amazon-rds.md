# Data breach risk due to a publicly exposed and vulnerable AWS EC2 instance with Amazon RDS database SQL query execution permissions
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001073
FType: Data breach risk due to a publicly exposed and vulnerable AWS EC2 instance with Amazon RDS database SQL query execution permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/data-breach-risk-due-to-a-publicly-exposed-and-vulnerable-aws-ec2-instance-with-amazon-rds

## Description

Publicly exposed, vulnerable AWS EC2 instances with 'rds-data:ExecuteStatement' and 'rds-data:BatchExecuteStatement' permissions risk database breaches via unauthorized SQL query execution. Attackers could exploit this attack path by leveraging publicly accessible vulnerabilities on the EC2 instance to gain initial access. Successful exploitation allows execution of arbitrary SQL commands against the linked Amazon RDS database, potentially resulting in data exfiltration, modification, or deletion. Mitigate this risk by immediately patching all critical and high vulnerabilities on the affected EC2 instance. Restrict network access to the instance, allowing only necessary inbound connections. This reduces the attack surface and limits potential unauthorized access. Avoid this risk by implementing principle of least privilege; only grant the minimum necessary database permissions to the EC2 instance. Regularly review and update security groups to minimize public exposure. Implement robust intrusion detection and response capabilities.

## Remediation

[shared B0257]
