# Azure Network Security Group allows all traffic on NetBIOS (UDP Port 138)

ID: posture/detection-rules-azure-network-security-group-allows-all-traffic-on-netbios-udp-port-138
Severity: Medium
Type: Detection
MITRE: T1190 (T1190) (T1190)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Network Security Groups (NSGs) permitting unrestricted inbound NetBIOS (UDP port 138) traffic pose a significant security risk. This misconfiguration exposes Virtual Machines to unauthorized network access and potential attacks. NetBIOS, used for name resolution on older Windows networks, relies on UDP port 138. Allowing all inbound traffic on this port enables attackers to easily scan and identify vulnerable Virtual Machines. Successful exploitation could lead to lateral movement within the network, data exfiltration, and complete compromise of affected systems. Untrusted IPs can easily exploit this. The impact of this misconfiguration is substantial, ranging from network reconnaissance and denial-of-service attacks to full system compromise. Restricting NetBIOS access to known, trusted IP addresses prevents unauthorized network scans and limits the potential attack surface. This best practice ensures only legitimate network communication is allowed. To mitigate this risk, implement restrictive Network Security Group rules. Allow inbound NetBIOS traffic only from explicitly trusted IP addresses. Regularly review and update these rules to reflect changes in your network infrastructure and security posture. Continuously monitor network traffic for suspicious activity on port 138.

## Response

Manual steps: Azure Security Group - Manual remediation steps: Before making any changes, please check the impact to your applications/services. Evaluate whether you want to edit the rule and limit access to specific users, hosts, and services only, deny access, or delete the rule completely. Log in to the Azure Portal. Select 'All services'. Select 'Network security groups', under NETWORKING. Select the Network security group you need to modify. Select 'Inbound security rules' under Settings. Select the rule you need to modify, and edit it to allow specific IP addresses OR set the 'Action' to 'Deny' OR 'Delete' the rule based on your requirement. 'Save' your changes.
