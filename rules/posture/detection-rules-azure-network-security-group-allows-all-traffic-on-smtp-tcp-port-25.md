# Azure Network Security Group allows all traffic on SMTP (TCP Port 25)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_GROUP
Clouds: AZURE
FID: 60000199
FType: Azure Network Security Group allows all traffic on SMTP (TCP Port 25)
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1686.001 (T1686.001)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-network-security-group-allows-all-traffic-on-smtp-tcp-port-25

## Description

Azure Network Security Groups (NSGs) permitting all inbound traffic on TCP port 25 (SMTP) pose a significant security risk. This misconfiguration exposes the associated Virtual Machines to unauthorized SMTP access, enabling attackers to send spam, relay malicious emails, or compromise email servers. The NSG's rule allowing unrestricted inbound SMTP traffic bypasses crucial security controls. Without proper filtering, any untrusted IP address can connect to the Virtual Machine's SMTP service. This creates opportunities for attackers to exploit the open port, initiating denial-of-service attacks, data breaches, or malware distribution through email. Such a misconfiguration could lead to significant reputational damage, financial losses, and regulatory non-compliance. Restricting SMTP access to trusted sources ensures that only authorized parties can interact with the mail server, thus minimizing the attack surface and reducing the risk of compromise. Proactive control over email traffic is essential for maintaining a secure environment. To mitigate this risk, implement NSG rules that allow SMTP traffic only from explicitly defined, trusted IP addresses or subnets. Regularly review and update these rules as needed. Consider using additional security measures such as email authentication protocols to further enhance email security.

## Remediation

[shared B0252]
