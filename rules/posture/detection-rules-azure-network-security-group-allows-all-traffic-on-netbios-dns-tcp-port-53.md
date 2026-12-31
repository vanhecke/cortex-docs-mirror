# Azure Network Security Group allows all traffic on NetBIOS DNS (TCP Port 53)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_GROUP
Clouds: AZURE
FID: 60000205
FType: Azure Network Security Group allows all traffic on NetBIOS DNS (TCP Port 53)
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-network-security-group-allows-all-traffic-on-netbios-dns-tcp-port-53

## Description

Azure Network Security Groups (NSGs) permitting unrestricted inbound traffic on DNS TCP port 53 represent a significant security risk. This misconfiguration exposes Virtual Machines to potential attacks and data breaches. The NSG's role is to control network traffic to and from Azure resources. Allowing all inbound traffic on port 53 bypasses this crucial security layer. Attackers could leverage this to perform DNS amplification attacks, exfiltration of sensitive data through DNS tunneling, or compromise Virtual Machines through malicious DNS responses. Untrusted IPs could easily gain unauthorized access. The impact of this misconfiguration could include DNS spoofing, denial-of-service attacks, and data breaches. Restricting access to known, trusted IP addresses for DNS minimizes the attack surface and enhances security posture. This principle of least privilege is essential for mitigating risks. Implement a principle of least privilege by configuring NSGs to allow DNS traffic only from explicitly defined, trusted IP addresses. Regularly review and update the allowed IP addresses. Employ network segmentation to further isolate resources and minimize the impact of a potential breach.

## Remediation

[shared B0256]
