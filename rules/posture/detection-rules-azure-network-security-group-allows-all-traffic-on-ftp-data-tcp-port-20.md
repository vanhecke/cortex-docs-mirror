# Azure Network Security Group allows all traffic on FTP-Data (TCP Port 20)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_GROUP
Clouds: AZURE
FID: 60000198
FType: Azure Network Security Group allows all traffic on FTP-Data (TCP Port 20)
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1133 (T1133)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-network-security-group-allows-all-traffic-on-ftp-data-tcp-port-20

## Description

Azure Network Security Groups (NSGs) permitting all inbound traffic on FTP-Data port 20 represent a significant security misconfiguration. This exposes Virtual Machines to unauthorized access and potential data breaches. The FTP-Data port (TCP 20) is used for transferring files. An NSG rule allowing unrestricted inbound traffic on this port bypasses fundamental security controls. Attackers could exploit this misconfiguration to anonymously access and potentially exfiltrate sensitive data from the affected Virtual Machines. Lack of proper access control increases the risk of data breaches and compromises. The impact of this misconfiguration includes unauthorized file access, data exfiltration, and potential malware infections. Restricting access to known IP addresses minimizes the attack surface and ensures only authorized entities can connect. This best practice limits the potential damage from a compromised account or system. To mitigate this risk, implement NSG rules that only allow FTP-Data traffic from explicitly trusted IP addresses. Regularly review and update these rules, removing any unnecessary or outdated entries. Consider using more secure protocols like SFTP or FTPS instead of FTP, which lack built-in security features.

## Remediation

[shared B0252]
