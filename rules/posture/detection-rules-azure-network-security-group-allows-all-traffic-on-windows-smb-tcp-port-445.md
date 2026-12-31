# Azure Network Security Group allows all traffic on Windows SMB (TCP Port 445)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_GROUP
Clouds: AZURE
FID: 60000201
FType: Azure Network Security Group allows all traffic on Windows SMB (TCP Port 445)
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1686.001 (T1686.001)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-network-security-group-allows-all-traffic-on-windows-smb-tcp-port-445

## Description

Azure Network Security Groups (NSGs) permitting unrestricted inbound traffic on TCP port 445, used by the Windows Server Message Block (SMB) protocol, pose a significant security risk. This misconfiguration exposes systems to unauthorized access and potential attacks. The SMB protocol facilitates file and printer sharing, and allowing unrestricted access on port 445 enables attackers to easily access shared resources. Untrusted IPs can exploit this misconfiguration to gain unauthorized access to sensitive data or execute malicious code, leading to data breaches or system compromises. Restricting access only to trusted sources mitigates this risk. The impact of this misconfiguration could range from data exfiltration and ransomware attacks to complete system compromise. Implementing least privilege access by limiting access to specific IPs, or using trusted services, reduces the attack surface and minimizes the potential damage. Restricting SMB access to authorized entities ensures that only legitimate users can access shared resources. To remediate this issue, review and modify the NSG rules. Restrict inbound traffic on TCP port 445 to only trusted IP addresses or virtual networks. Consider implementing application gateways or web application firewalls for additional security layers. Regularly review and update NSG rules to reflect changes in network infrastructure and security requirements.

## Remediation

[shared B0256]
