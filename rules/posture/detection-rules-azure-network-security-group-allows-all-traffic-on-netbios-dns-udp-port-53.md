# Azure Network Security Group allows all traffic on NetBIOS DNS (UDP Port 53)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_GROUP
Clouds: AZURE
FID: 60000200
FType: Azure Network Security Group allows all traffic on NetBIOS DNS (UDP Port 53)
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-network-security-group-allows-all-traffic-on-netbios-dns-udp-port-53

## Description

Azure Network Security Groups (NSGs) permitting all inbound traffic on UDP port 53 (DNS) represent a significant security misconfiguration. This allows any device to query the DNS server within the NSG's scope, potentially leading to DNS amplification attacks or unauthorized DNS queries. The DNS service, while crucial for network functionality, requires careful access control. Openly allowing all inbound traffic on UDP port 53 exposes the DNS server to potential attacks. Malicious actors could exploit this to perform DNS amplification attacks, launching DDoS attacks against other targets. Compromising the DNS server itself also risks redirecting internal traffic to malicious domains. The impact of this misconfiguration could be severe, ranging from denial-of-service attacks disrupting services to unauthorized data exfiltration through DNS tunneling. Restricting DNS access to only trusted sources prevents attackers from leveraging the DNS server for malicious activities and protects the integrity of internal network communication. To mitigate this risk, configure the NSG to only allow DNS traffic from explicitly trusted IP addresses. Implement strict rules, allowing only specific IP addresses or subnets known to require DNS access. Regularly review and update these rules, removing any obsolete or unnecessary entries. Monitor DNS server logs for suspicious activity.

## Remediation

[shared B0256]
