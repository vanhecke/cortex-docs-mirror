# Azure Network Security Group allows all traffic on CIFS (UDP Port 445)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_GROUP
Clouds: AZURE
FID: 60000202
FType: Azure Network Security Group allows all traffic on CIFS (UDP Port 445)
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1686.001 (T1686.001)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-network-security-group-allows-all-traffic-on-cifs-udp-port-445

## Description

Azure Network Security Groups (NSGs) permitting unrestricted inbound traffic on UDP port 445 (CIFS/SMB) pose a significant security risk. This misconfiguration exposes systems to various attacks, including unauthorized access and malware propagation. The Azure NSG's rule allowing all traffic on UDP port 445 bypasses crucial security controls. Unrestricted access to this port enables attackers to easily exploit known vulnerabilities in the Server Message Block (SMB) protocol. This could lead to data breaches, ransomware infections, or complete system compromise via techniques like brute-forcing credentials or exploiting unpatched services. The impact of this misconfiguration includes potential data loss, service disruption, and significant financial consequences due to remediation efforts, regulatory penalties, and reputational damage. Restricting access to this port using only explicitly trusted IP addresses, and specific users or services, is critical to minimizing attack surface and improving security posture. To mitigate this risk, implement a least privilege model by creating NSG rules that explicitly allow only necessary traffic on port 445. Restrict access to known trusted IP addresses, specific users or services. Regularly review and update these rules to remove any obsolete or overly permissive entries. Proactive monitoring for suspicious activity on port 445 is also recommended.

## Remediation

[shared B0256]
