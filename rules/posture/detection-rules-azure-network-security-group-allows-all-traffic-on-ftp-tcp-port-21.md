# Azure Network Security Group allows all traffic on FTP (TCP Port 21)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_GROUP
Clouds: AZURE
FID: 60000197
FType: Azure Network Security Group allows all traffic on FTP (TCP Port 21)
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1133 (T1133)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-network-security-group-allows-all-traffic-on-ftp-tcp-port-21

## Description

Azure Network Security Groups (NSGs) permitting unrestricted inbound FTP traffic (TCP port 21) pose a significant security risk. This misconfiguration exposes resources to unauthorized access and potential data breaches. The FTP service, by default, allows both data and control connections over port 21. Openly allowing all inbound traffic on this port bypasses basic network security controls. Attackers can easily exploit this to gain unauthorized access, potentially leading to data exfiltration, malware infections, or complete server compromise. Untrusted IPs can easily initiate connections. The impact of this misconfiguration includes data breaches, unauthorized access to sensitive data, and potential compliance violations. Restricting FTP access to only known trusted IP addresses significantly reduces the attack surface, limiting potential damage from a successful breach. This best practice minimizes the risk of unauthorized access and improves overall security posture. To mitigate this risk, restrict inbound FTP access to only specific, trusted IP addresses using NSG rules. Configure explicit allow rules for trusted IPs and deny all other inbound traffic on port 21. Regularly review and update these rules to reflect changes in network configurations and authorized users. Consider using more secure protocols like SFTP in place of FTP.

## Remediation

[shared B0256]
