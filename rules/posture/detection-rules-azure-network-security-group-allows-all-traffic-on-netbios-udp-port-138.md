# Azure Network Security Group allows all traffic on NetBIOS (UDP Port 138)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_GROUP
Clouds: AZURE
FID: 60000203
FType: Azure Network Security Group allows all traffic on NetBIOS (UDP Port 138)
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-network-security-group-allows-all-traffic-on-netbios-udp-port-138

## Description

Azure Network Security Groups (NSGs) permitting unrestricted inbound NetBIOS (UDP port 138) traffic pose a significant security risk. This misconfiguration exposes Virtual Machines to unauthorized network access and potential attacks. NetBIOS, used for name resolution on older Windows networks, relies on UDP port 138. Allowing all inbound traffic on this port enables attackers to easily scan and identify vulnerable Virtual Machines. Successful exploitation could lead to lateral movement within the network, data exfiltration, and complete compromise of affected systems. Untrusted IPs can easily exploit this. The impact of this misconfiguration is substantial, ranging from network reconnaissance and denial-of-service attacks to full system compromise. Restricting NetBIOS access to known, trusted IP addresses prevents unauthorized network scans and limits the potential attack surface. This best practice ensures only legitimate network communication is allowed. To mitigate this risk, implement restrictive Network Security Group rules. Allow inbound NetBIOS traffic only from explicitly trusted IP addresses. Regularly review and update these rules to reflect changes in your network infrastructure and security posture. Continuously monitor network traffic for suspicious activity on port 138.

## Remediation

[shared B0252]
