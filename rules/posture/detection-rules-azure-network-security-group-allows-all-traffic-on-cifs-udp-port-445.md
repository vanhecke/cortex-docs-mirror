# Azure Network Security Group allows all traffic on CIFS (UDP Port 445)

ID: posture/detection-rules-azure-network-security-group-allows-all-traffic-on-cifs-udp-port-445
Severity: Medium
Type: Detection
MITRE: T1686.001 (T1686.001) (T1686.001)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Network Security Groups (NSGs) permitting unrestricted inbound traffic on UDP port 445 (CIFS/SMB) pose a significant security risk. This misconfiguration exposes systems to various attacks, including unauthorized access and malware propagation. The Azure NSG's rule allowing all traffic on UDP port 445 bypasses crucial security controls. Unrestricted access to this port enables attackers to easily exploit known vulnerabilities in the Server Message Block (SMB) protocol. This could lead to data breaches, ransomware infections, or complete system compromise via techniques like brute-forcing credentials or exploiting unpatched services. The impact of this misconfiguration includes potential data loss, service disruption, and significant financial consequences due to remediation efforts, regulatory penalties, and reputational damage. Restricting access to this port using only explicitly trusted IP addresses, and specific users or services, is critical to minimizing attack surface and improving security posture. To mitigate this risk, implement a least privilege model by creating NSG rules that explicitly allow only necessary traffic on port 445. Restrict access to known trusted IP addresses, specific users or services. Regularly review and update these rules to remove any obsolete or overly permissive entries. Proactive monitoring for suspicious activity on port 445 is also recommended.

## Response

Manual steps: Azure Security Group - Manual remediation steps: Before making any changes, please check the impact to your applications/services. Evaluate whether you want to edit the rule and limit access to specific users, hosts, and services only, deny access, or delete the rule completely. Log in to the Azure Portal. Select 'All services'. Select 'Network security groups', under NETWORKING. Select the Network security group you need to modify. Select 'Inbound security rules' under Settings. Select the rule you need to modify, and edit it to allow specific IP addresses OR set the 'Action' to 'Deny' OR 'Delete' the rule based on your requirement. 'Save' your changes.
