# Unauthorized critical database service modifications risk due to a publicly exposed and vulnerable AWS EC2 instance with database management 'write' permissions
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001057
FType: Unauthorized critical database service modifications risk due to a publicly exposed and vulnerable AWS EC2 instance with database management 'write' permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/unauthorized-critical-database-service-modifications-risk-due-to-a-ec2-instance-16a96724

## Description

Unauthorized modification of critical database services is a significant security risk stemming from publicly accessible, vulnerable AWS EC2 instances possessing excessive database management permissions. Attackers could exploit publicly exposed vulnerabilities on these EC2 instances to gain unauthorized access. With 'write' permissions like 'rds:ModifyDBInstance' or 'dynamodb:UpdateTable', they could then modify or delete critical database data, potentially leading to data breaches, service disruptions, or data corruption. Mitigate this risk by implementing least privilege access control. Restrict EC2 instance permissions to only those absolutely necessary for its operational function. Regularly review and revoke unnecessary permissions. Furthermore, ensure all EC2 instances are protected by firewalls and have up-to-date security patches applied. Immediately revoke excessive 'write' permissions from compromised EC2 instances. Implement robust vulnerability scanning and patching processes. Restrict public access to EC2 instances whenever possible; utilize security groups and network ACLs effectively.

## Remediation

[shared B0253]
