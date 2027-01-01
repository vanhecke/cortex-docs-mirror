# Azure Network Security Group allows all traffic on MSQL (TCP Port 4333)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_GROUP
Clouds: AZURE
FID: 60000193
FType: Azure Network Security Group allows all traffic on MSQL (TCP Port 4333)
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1686.001 (T1686.001)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-network-security-group-allows-all-traffic-on-msql-tcp-port-4333

## Description

Azure Network Security Groups (NSGs) permitting unrestricted inbound traffic on TCP port 4333, used by MSQL, pose a significant security risk. The NSG's rule allowing all traffic on port 4333 exposes MSQL instances to unauthorized access from any IP address. Untrusted IPs can connect to the database, leading to data breaches, unauthorized data modification, or even complete server compromise. Attackers could exploit this misconfiguration to gain unauthorized access and execute malicious activities. The impact of this misconfiguration includes data loss, regulatory fines for non-compliance, reputational damage, and potential financial losses. Restricting access to known IP addresses, and only allowing necessary traffic, significantly reduces the attack surface and enhances the security posture. To mitigate this, configure NSGs to only allow inbound traffic on port 4333 from explicitly trusted IP addresses. Implement least privilege access control, limiting access only to authorized users and applications. Regularly review and update the allowed IP address list to reflect current requirements.

## Remediation

[shared B0252]
