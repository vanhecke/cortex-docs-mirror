# Azure Network Security Group allows all traffic on SQL Server (UDP Port 1434)

ID: posture/detection-rules-azure-network-security-group-allows-all-traffic-on-sql-server-udp-port-1434
Severity: Medium
Type: Detection
MITRE: T1686.001 (T1686.001) (T1686.001)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Network Security Groups (NSGs) permitting all traffic on SQL Server's UDP port 1434 represent a significant security misconfiguration. This exposes SQL Server instances to unauthorized access from any IP address. The NSG's rule allowing all traffic on UDP port 1434 for SQL Server bypasses fundamental security controls. Untrusted IPs can connect to the SQL Server, potentially leading to data breaches, unauthorized database modifications, or complete server compromise. Attackers could exploit this to gain access to sensitive information or deploy malware. The impact of this misconfiguration is severe, ranging from data exfiltration and financial loss to reputational damage and regulatory fines. Restricting access to known, trusted IPs only minimizes the attack surface and strengthens the security posture. This ensures only authorized entities can interact with the SQL Server. To remediate, implement NSG rules that allow inbound UDP traffic on port 1434 only from explicitly defined, trusted IP addresses. Regularly review and update this list, removing obsolete entries. Consider using Azure Private Link for enhanced security, isolating the SQL Server from public networks.

## Response

Manual steps: Azure Security Group - Manual remediation steps: Before making any changes, please check the impact to your applications/services. Evaluate whether you want to edit the rule and limit access to specific users, hosts, and services only, deny access, or delete the rule completely. Log in to the Azure Portal. Select 'All services'. Select 'Network security groups', under NETWORKING. Select the Network security group you need to modify. Select 'Inbound security rules' under Settings. Select the rule you need to modify, and edit it to allow specific IP addresses OR set the 'Action' to 'Deny' OR 'Delete' the rule based on your requirement. 'Save' your changes.
