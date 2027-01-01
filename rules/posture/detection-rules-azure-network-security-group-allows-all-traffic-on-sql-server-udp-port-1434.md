# Azure Network Security Group allows all traffic on SQL Server (UDP Port 1434)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_GROUP
Clouds: AZURE
FID: 60000192
FType: Azure Network Security Group allows all traffic on SQL Server (UDP Port 1434)
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1686.001 (T1686.001)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-network-security-group-allows-all-traffic-on-sql-server-udp-port-1434

## Description

Azure Network Security Groups (NSGs) permitting all traffic on SQL Server's UDP port 1434 represent a significant security misconfiguration. This exposes SQL Server instances to unauthorized access from any IP address. The NSG's rule allowing all traffic on UDP port 1434 for SQL Server bypasses fundamental security controls. Untrusted IPs can connect to the SQL Server, potentially leading to data breaches, unauthorized database modifications, or complete server compromise. Attackers could exploit this to gain access to sensitive information or deploy malware. The impact of this misconfiguration is severe, ranging from data exfiltration and financial loss to reputational damage and regulatory fines. Restricting access to known, trusted IPs only minimizes the attack surface and strengthens the security posture. This ensures only authorized entities can interact with the SQL Server. To remediate, implement NSG rules that allow inbound UDP traffic on port 1434 only from explicitly defined, trusted IP addresses. Regularly review and update this list, removing obsolete entries. Consider using Azure Private Link for enhanced security, isolating the SQL Server from public networks.

## Remediation

[shared B0252]
