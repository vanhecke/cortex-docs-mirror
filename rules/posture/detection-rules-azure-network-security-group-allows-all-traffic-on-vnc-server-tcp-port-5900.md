# Azure Network Security Group allows all traffic on VNC Server (TCP Port 5900)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_GROUP
Clouds: AZURE
FID: 60000194
FType: Azure Network Security Group allows all traffic on VNC Server (TCP Port 5900)
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1133 (T1133)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-network-security-group-allows-all-traffic-on-vnc-server-tcp-port-5900

## Description

Azure Network Security Groups (NSGs) permitting all inbound traffic on TCP port 5900, used by VNC servers, present a significant security risk. VNC servers provide remote desktop access to Virtual Machines. An NSG rule allowing unrestricted inbound access on port 5900 exposes the Virtual Machine to unauthorized connections from untrusted IPs. Attackers can leverage this misconfiguration to gain unauthorized access, potentially leading to data breaches, lateral movement within the cloud environment, and complete compromise of the Virtual Machine. The impact of this misconfiguration includes sensitive data exposure, unauthorized access to Virtual Machines, and potential disruption of services. Restricting access to only known and trusted IPs mitigates the risk of unauthorized access and improves the overall security posture. To remediate this, configure the NSG to only allow inbound traffic on TCP port 5900 from explicitly defined, trusted IP addresses. Regularly review and update the allowed IP list to maintain a strong security posture. Consider using a jump box or bastion host for secure remote access instead of directly exposing the VNC server.

## Remediation

[shared B0256]
