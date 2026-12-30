# Azure Network Security Group allows all traffic on RDP Port 3389

ID: posture/detection-rules-azure-network-security-group-allows-all-traffic-on-rdp-port-3389
Severity: Medium
Type: Detection
MITRE: T1133 (T1133) (T1133)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Network Security Groups (NSGs) permitting unrestricted inbound traffic on RDP port 3389 represent a significant security risk. This misconfiguration exposes Virtual Machines to unauthorized remote access attempts. RDP port 3389 is frequently targeted by malicious actors. Allowing all traffic on this port eliminates any network-based access control, creating a large attack surface. Attackers can leverage this to gain unauthorized access to Virtual Machines, potentially leading to data breaches, lateral movement within the environment, and ransomware infections. The impact of this misconfiguration could be severe, ranging from data exfiltration and service disruption to complete system compromise. Restricting RDP access to only trusted IP addresses or specific users significantly reduces the likelihood of successful attacks. This is a critical security best practice to minimize the risk of unauthorized access. To mitigate this risk, implement NSG rules that restrict inbound traffic on port 3389 to only known and trusted IP addresses. Regularly review and update these rules, removing any unnecessary or outdated entries. Consider using Azure Bastion for secure remote access to Virtual Machines as an alternative to directly exposing RDP.

## Response

Manual steps: Azure Security Group - Manual remediation steps: Before making any changes, please check the impact to your applications/services. Evaluate whether you want to edit the rule and limit access to specific users, hosts, and services only, deny access, or delete the rule completely. Log in to the Azure Portal. Select 'All services'. Select 'Network security groups', under NETWORKING. Select the Network security group you need to modify. Select 'Inbound security rules' under Settings. Select the rule you need to modify, and edit it to allow specific IP addresses OR set the 'Action' to 'Deny' OR 'Delete' the rule based on your requirement. 'Save' your changes.
