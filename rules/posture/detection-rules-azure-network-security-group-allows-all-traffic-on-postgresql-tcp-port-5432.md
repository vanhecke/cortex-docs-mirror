# Azure Network Security Group allows all traffic on PostgreSQL (TCP Port 5432)

ID: posture/detection-rules-azure-network-security-group-allows-all-traffic-on-postgresql-tcp-port-5432
Severity: Medium
Type: Detection
MITRE: T1686.001 (T1686.001) (T1686.001)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Network Security Groups (NSGs) permitting all inbound traffic on TCP port 5432, used by PostgreSQL databases, pose a significant security risk. PostgreSQL databases, often containing sensitive data, are exposed to unauthorized access if NSGs lack appropriate inbound rules. Untrusted IPs can connect to the database, leading to data breaches, unauthorized modifications, or denial-of-service attacks. Open access to port 5432 bypasses essential security controls, increasing the attack surface. The impact of this misconfiguration includes data exfiltration, database corruption, and service disruption. Restricting access to only trusted IPs significantly reduces the likelihood of successful attacks. This best practice minimizes the potential impact of a compromised database. Implement a least privilege approach. Configure NSGs to allow inbound TCP port 5432 connections only from explicitly trusted IP addresses or virtual networks. Regularly review and update the allowed IP list, removing any that are no longer needed. Consider using private endpoints to further enhance security.

## Response

Manual steps: Azure Security Group - Manual remediation steps: Before making any changes, please check the impact to your applications/services. Evaluate whether you want to edit the rule and limit access to specific users, hosts, and services only, deny access, or delete the rule completely. Log in to the Azure Portal. Select 'All services'. Select 'Network security groups', under NETWORKING. Select the Network security group you need to modify. Select 'Inbound security rules' under Settings. Select the rule you need to modify, and edit it to allow specific IP addresses OR set the 'Action' to 'Deny' OR 'Delete' the rule based on your requirement. 'Save' your changes.
