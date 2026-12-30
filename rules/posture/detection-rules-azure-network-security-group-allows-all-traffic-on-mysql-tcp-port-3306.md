# Azure Network Security Group allows all traffic on MySQL (TCP Port 3306)

ID: posture/detection-rules-azure-network-security-group-allows-all-traffic-on-mysql-tcp-port-3306
Severity: Medium
Type: Detection
MITRE: T1686.001 (T1686.001) (T1686.001)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Network Security Groups (NSGs) permitting unrestricted inbound traffic on TCP port 3306, the default MySQL port, pose a significant security risk. The NSG's rule allowing all traffic on port 3306 exposes all associated Virtual Machines to unauthorized MySQL access. Untrusted IPs can connect to the database, leading to data breaches, unauthorized modifications, or complete database compromise. Malicious actors could exploit this misconfiguration to gain control over sensitive data or the entire system. The impact of this misconfiguration could be severe, ranging from data loss and financial repercussions to reputational damage and regulatory fines. Restricting access to only trusted sources mitigates the risk of unauthorized access and ensures the confidentiality, integrity, and availability of the database. To remediate this, explicitly deny all inbound traffic on port 3306 by default. Then, create specific NSG rules allowing access only from explicitly trusted IP addresses or virtual networks. Regularly review and update these rules to maintain a secure posture and reflect any changes in your environment.

## Response

Manual steps: Azure Security Group - Manual remediation steps: Before making any changes, please check the impact to your applications/services. Evaluate whether you want to edit the rule and limit access to specific users, hosts, and services only, deny access, or delete the rule completely. Log in to the Azure Portal. Select 'All services'. Select 'Network security groups', under NETWORKING. Select the Network security group you need to modify. Select 'Inbound security rules' under Settings. Select the rule you need to modify, and edit it to allow specific IP addresses OR set the 'Action' to 'Deny' OR 'Delete' the rule based on your requirement. 'Save' your changes.
