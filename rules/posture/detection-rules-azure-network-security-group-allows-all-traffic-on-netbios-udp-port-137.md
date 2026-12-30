# Azure Network Security Group allows all traffic on NetBIOS (UDP Port 137)

ID: posture/detection-rules-azure-network-security-group-allows-all-traffic-on-netbios-udp-port-137
Severity: Medium
Type: Detection
MITRE: T1190 (T1190) (T1190)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Network Security Groups (NSGs) permitting unrestricted inbound traffic on NetBIOS UDP port 137 represent a significant security misconfiguration. This exposes virtual machines to potential attacks and unauthorized access. NetBIOS, used for name resolution on older networks, is often targeted by attackers. Allowing all inbound traffic on port 137 bypasses critical security controls, enabling attackers to easily scan and enumerate network devices. A compromised machine could then be used as a pivot point for lateral movement within the organization's network. The impact of this misconfiguration is broad, ranging from data breaches and service disruptions to complete network compromise. Restricting NetBIOS access to only trusted sources significantly reduces the attack surface and protects against unauthorized access attempts. This is crucial for maintaining data confidentiality, integrity, and availability. To mitigate this risk, review all NSG rules and ensure that only explicitly trusted IP addresses are permitted inbound access on UDP port 137. Implement a least privilege approach, allowing only necessary traffic. Regularly review and update the allowed IP addresses to reflect current needs and remove any outdated or unused entries.

## Response

Manual steps: Azure Security Group - Manual remediation steps: Before making any changes, please check the impact to your applications/services. Evaluate whether you want to edit the rule and limit access to specific users, hosts, and services only, deny access, or delete the rule completely. Log in to the Azure Portal. Select 'All services'. Select 'Network security groups', under NETWORKING. Select the Network security group you need to modify. Select 'Inbound security rules' under Settings. Select the rule you need to modify, and edit it to allow specific IP addresses OR set the 'Action' to 'Deny' OR 'Delete' the rule based on your requirement. 'Save' your changes.
