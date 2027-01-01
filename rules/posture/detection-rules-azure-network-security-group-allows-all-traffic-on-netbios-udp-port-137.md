# Azure Network Security Group allows all traffic on NetBIOS (UDP Port 137)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_GROUP
Clouds: AZURE
FID: 60000195
FType: Azure Network Security Group allows all traffic on NetBIOS (UDP Port 137)
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-network-security-group-allows-all-traffic-on-netbios-udp-port-137

## Description

Azure Network Security Groups (NSGs) permitting unrestricted inbound traffic on NetBIOS UDP port 137 represent a significant security misconfiguration. This exposes virtual machines to potential attacks and unauthorized access. NetBIOS, used for name resolution on older networks, is often targeted by attackers. Allowing all inbound traffic on port 137 bypasses critical security controls, enabling attackers to easily scan and enumerate network devices. A compromised machine could then be used as a pivot point for lateral movement within the organization's network. The impact of this misconfiguration is broad, ranging from data breaches and service disruptions to complete network compromise. Restricting NetBIOS access to only trusted sources significantly reduces the attack surface and protects against unauthorized access attempts. This is crucial for maintaining data confidentiality, integrity, and availability. To mitigate this risk, review all NSG rules and ensure that only explicitly trusted IP addresses are permitted inbound access on UDP port 137. Implement a least privilege approach, allowing only necessary traffic. Regularly review and update the allowed IP addresses to reflect current needs and remove any outdated or unused entries.

## Remediation

[shared B0252]
