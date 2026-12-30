# Azure Network Security Group with overly permissive outbound rule

ID: posture/detection-rules-azure-network-security-group-with-overly-permissive-outbound-rule
Severity: Medium
Type: Detection
MITRE: T1078.004 (T1078.004) (T1078.004)
Tactics: TA0004 (TA0004) (TA0004)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Overly permissive outbound rules in Azure Network Security Groups (NSGs) allow unauthorized outgoing network traffic, increasing the risk of data breaches and lateral movement within the cloud environment. Azure NSGs control network traffic flow based on rules defining source/destination IP addresses, ports, and protocols. An NSG with an outbound rule permitting traffic from 'any' source or a broad public IP range bypasses intended security controls. Attackers could exploit this misconfiguration to exfiltrate sensitive data or establish command-and-control channels undetected. The impact of this misconfiguration is significant, enabling attackers to easily bypass security measures. Restricting outbound traffic to known, trusted sources and specific ports minimizes the attack surface and limits the potential damage from a compromise. This is crucial for maintaining data confidentiality and integrity. To mitigate this, enforce least privilege by creating NSGs with highly specific outbound rules. Only allow outbound traffic to necessary destinations and ports. Regularly review and update NSG rules, removing outdated or overly permissive entries.

## Response

Manual steps: Azure Security Group - Manual remediation steps: Sign in to the Azure Portal On left Navigation, Click on All services Under NETWORKING, click on Network security groups Choose the reported resource Under SETTINGS, Click on Outbound security rules Identify the row which matches conditions mentioned below: Source: Any, public IPs Destination: Any Action: Allow Select the rule you need to modify, and edit it to allow specific IP addresses OR set the 'Action' to 'Deny' OR 'Delete' the rule based on your requirement.
