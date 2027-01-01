# Azure Network Security Group allows all traffic on PostgreSQL (TCP Port 5432)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_GROUP
Clouds: AZURE
FID: 60000190
FType: Azure Network Security Group allows all traffic on PostgreSQL (TCP Port 5432)
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1686.001 (T1686.001)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-network-security-group-allows-all-traffic-on-postgresql-tcp-port-5432

## Description

Azure Network Security Groups (NSGs) permitting all inbound traffic on TCP port 5432, used by PostgreSQL databases, pose a significant security risk. PostgreSQL databases, often containing sensitive data, are exposed to unauthorized access if NSGs lack appropriate inbound rules. Untrusted IPs can connect to the database, leading to data breaches, unauthorized modifications, or denial-of-service attacks. Open access to port 5432 bypasses essential security controls, increasing the attack surface. The impact of this misconfiguration includes data exfiltration, database corruption, and service disruption. Restricting access to only trusted IPs significantly reduces the likelihood of successful attacks. This best practice minimizes the potential impact of a compromised database. Implement a least privilege approach. Configure NSGs to allow inbound TCP port 5432 connections only from explicitly trusted IP addresses or virtual networks. Regularly review and update the allowed IP list, removing any that are no longer needed. Consider using private endpoints to further enhance security.

## Remediation

[shared B0252]
