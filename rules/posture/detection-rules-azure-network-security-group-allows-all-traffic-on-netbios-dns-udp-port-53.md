# Azure Network Security Group allows all traffic on NetBIOS DNS (UDP Port 53)

ID: posture/detection-rules-azure-network-security-group-allows-all-traffic-on-netbios-dns-udp-port-53
Severity: Medium
Type: Detection
MITRE: T1190 (T1190) (T1190)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Network Security Groups (NSGs) permitting all inbound traffic on UDP port 53 (DNS) represent a significant security misconfiguration. This allows any device to query the DNS server within the NSG's scope, potentially leading to DNS amplification attacks or unauthorized DNS queries. The DNS service, while crucial for network functionality, requires careful access control. Openly allowing all inbound traffic on UDP port 53 exposes the DNS server to potential attacks. Malicious actors could exploit this to perform DNS amplification attacks, launching DDoS attacks against other targets. Compromising the DNS server itself also risks redirecting internal traffic to malicious domains. The impact of this misconfiguration could be severe, ranging from denial-of-service attacks disrupting services to unauthorized data exfiltration through DNS tunneling. Restricting DNS access to only trusted sources prevents attackers from leveraging the DNS server for malicious activities and protects the integrity of internal network communication. To mitigate this risk, configure the NSG to only allow DNS traffic from explicitly trusted IP addresses. Implement strict rules, allowing only specific IP addresses or subnets known to require DNS access. Regularly review and update these rules, removing any obsolete or unnecessary entries. Monitor DNS server logs for suspicious activity.

## Response

Manual steps: Azure Security Group - Manual remediation steps: Before making any changes, please check the impact to your applications/services. Evaluate whether you want to edit the rule and limit access to specific users, hosts, and services only, deny access, or delete the rule completely. Log in to the Azure Portal. Select 'All services'. Select 'Network security groups', under NETWORKING. Select the Network security group you need to modify. Select 'Inbound security rules' under Settings. Select the rule you need to modify, and edit it to allow specific IP addresses OR set the 'Action' to 'Deny' OR 'Delete' the rule based on your requirement. 'Save' your changes.
