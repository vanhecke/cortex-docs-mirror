# Azure Network Security Group allows all traffic on SQL Server (TCP Port 1433)

ID: posture/detection-rules-azure-network-security-group-allows-all-traffic-on-sql-server-tcp-port-1433
Severity: Medium
Type: Detection
MITRE: T1686.001 (T1686.001) (T1686.001)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Network Security Groups (NSGs) permitting all inbound traffic on TCP port 1433, the default port for SQL Server, pose a significant security risk. The NSG's rule allowing all traffic on port 1433 exposes the SQL Server instance to unauthorized access from any IP address. Untrusted IPs can easily connect, leading to data breaches, unauthorized database modifications, or even complete server compromise. This misconfiguration bypasses intended access controls. Such unrestricted access could result in data exfiltration, service disruption, or complete system takeover. Restricting access to only trusted IP addresses or approved virtual networks significantly reduces the attack surface and limits the impact of potential breaches. This is crucial for maintaining data integrity and confidentiality. To mitigate this risk, implement restrictive NSG rules allowing inbound connections on port 1433 only from explicitly defined trusted IP addresses or virtual networks. Regularly review and update these rules as your network infrastructure changes.

## Response

Manual steps: Azure Security Group - Manual remediation steps: Before making any changes, please check the impact to your applications/services. Evaluate whether you want to edit the rule and limit access to specific users, hosts, and services only, deny access, or delete the rule completely. Log in to the Azure Portal. Select 'All services'. Select 'Network security groups', under NETWORKING. Select the Network security group you need to modify. Select 'Inbound security rules' under Settings. Select the rule you need to modify, and edit it to allow specific IP addresses OR set the 'Action' to 'Deny' OR 'Delete' the rule based on your requirement. 'Save' your changes.
