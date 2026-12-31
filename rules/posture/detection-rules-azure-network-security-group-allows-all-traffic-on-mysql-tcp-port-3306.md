# Azure Network Security Group allows all traffic on MySQL (TCP Port 3306)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_GROUP
Clouds: AZURE
FID: 60000189
FType: Azure Network Security Group allows all traffic on MySQL (TCP Port 3306)
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1686.001 (T1686.001)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-network-security-group-allows-all-traffic-on-mysql-tcp-port-3306

## Description

Azure Network Security Groups (NSGs) permitting unrestricted inbound traffic on TCP port 3306, the default MySQL port, pose a significant security risk. The NSG's rule allowing all traffic on port 3306 exposes all associated Virtual Machines to unauthorized MySQL access. Untrusted IPs can connect to the database, leading to data breaches, unauthorized modifications, or complete database compromise. Malicious actors could exploit this misconfiguration to gain control over sensitive data or the entire system. The impact of this misconfiguration could be severe, ranging from data loss and financial repercussions to reputational damage and regulatory fines. Restricting access to only trusted sources mitigates the risk of unauthorized access and ensures the confidentiality, integrity, and availability of the database. To remediate this, explicitly deny all inbound traffic on port 3306 by default. Then, create specific NSG rules allowing access only from explicitly trusted IP addresses or virtual networks. Regularly review and update these rules to maintain a secure posture and reflect any changes in your environment.

## Remediation

[shared B0256]
