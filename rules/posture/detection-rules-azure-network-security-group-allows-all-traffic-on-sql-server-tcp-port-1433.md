# Azure Network Security Group allows all traffic on SQL Server (TCP Port 1433)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_GROUP
Clouds: AZURE
FID: 60000191
FType: Azure Network Security Group allows all traffic on SQL Server (TCP Port 1433)
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1686.001 (T1686.001)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-network-security-group-allows-all-traffic-on-sql-server-tcp-port-1433

## Description

Azure Network Security Groups (NSGs) permitting all inbound traffic on TCP port 1433, the default port for SQL Server, pose a significant security risk. The NSG's rule allowing all traffic on port 1433 exposes the SQL Server instance to unauthorized access from any IP address. Untrusted IPs can easily connect, leading to data breaches, unauthorized database modifications, or even complete server compromise. This misconfiguration bypasses intended access controls. Such unrestricted access could result in data exfiltration, service disruption, or complete system takeover. Restricting access to only trusted IP addresses or approved virtual networks significantly reduces the attack surface and limits the impact of potential breaches. This is crucial for maintaining data integrity and confidentiality. To mitigate this risk, implement restrictive NSG rules allowing inbound connections on port 1433 only from explicitly defined trusted IP addresses or virtual networks. Regularly review and update these rules as your network infrastructure changes.

## Remediation

[shared B0252]
