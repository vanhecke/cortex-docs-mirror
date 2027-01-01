# Azure Network Security Group allows all traffic on VNC Listener (TCP Port 5500)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_GROUP
Clouds: AZURE
FID: 60000204
FType: Azure Network Security Group allows all traffic on VNC Listener (TCP Port 5500)
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1133 (T1133)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-network-security-group-allows-all-traffic-on-vnc-listener-tcp-port-5500

## Description

Azure Network Security Groups (NSGs) permitting unrestricted inbound traffic on TCP port 5500, the VNC listener port, pose a significant security risk. Unrestricted access allows unauthorized connections to Virtual Machines, potentially leading to unauthorized access and control. The VNC listener allows remote desktop access to Virtual Machines. An NSG rule permitting all traffic on TCP port 5500 exposes Virtual Machines to attacks from untrusted IPs. Attackers could gain unauthorized access, leading to data breaches, system compromise, or lateral movement within the network. The impact of this misconfiguration includes complete compromise of the Virtual Machine, potential data exfiltration, and disruption of services. Restricting access to known trusted IPs minimizes the attack surface and protects against unauthorized access. Only authorized users and systems should be permitted to connect via VNC. Mitigate this risk by creating restrictive NSG rules allowing only specific, trusted IP addresses to access TCP port 5500. Regularly review and update these rules as needed, revoking access for IPs that are no longer trusted. Consider using alternative, more secure remote management tools when feasible.

## Remediation

[shared B0252]
