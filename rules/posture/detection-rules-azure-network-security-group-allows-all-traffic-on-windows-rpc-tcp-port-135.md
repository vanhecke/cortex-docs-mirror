# Azure Network Security Group allows all traffic on Windows RPC (TCP Port 135)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_GROUP
Clouds: AZURE
FID: 60000188
FType: Azure Network Security Group allows all traffic on Windows RPC (TCP Port 135)
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1686.001 (T1686.001)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-network-security-group-allows-all-traffic-on-windows-rpc-tcp-port-135

## Description

Unrestricted inbound access on TCP port 135 (Windows RPC) within Azure Network Security Groups poses a significant security risk. This allows attackers to potentially exploit vulnerabilities in RPC services, leading to unauthorized access and control of affected Virtual Machines. Azure Network Security Groups (NSGs) control network traffic to and from Azure resources. Improperly configured NSGs, specifically those permitting unrestricted inbound traffic on port 135, bypass essential security controls. Attackers can leverage this misconfiguration to initiate various attacks, including remote code execution, data exfiltration, and lateral movement within the cloud environment. The impact of this misconfiguration could range from unauthorized access to sensitive data and resources to complete compromise of Virtual Machines. Restricting access to known trusted IP addresses significantly reduces the attack surface, improving the overall security posture. This is crucial for protecting against both automated scans and targeted attacks exploiting known RPC vulnerabilities. Implement least privilege access by configuring NSGs to allow inbound traffic on port 135 only from explicitly trusted IP addresses or specific Virtual Machines. Regularly review and update the NSG rules, ensuring only necessary traffic is permitted. Utilize network segmentation to further isolate Virtual Machines and limit the impact of potential breaches.

## Remediation

[shared B0252]
