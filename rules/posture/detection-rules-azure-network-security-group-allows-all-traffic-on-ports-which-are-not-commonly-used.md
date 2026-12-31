# Azure Network Security Group allows all traffic on ports which are not commonly used
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_GROUP
Clouds: AZURE
FID: 60000549
FType: Azure Network Security Group allows all traffic on ports which are not commonly used
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1686.001 (T1686.001)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-network-security-group-allows-all-traffic-on-ports-which-are-not-commonly-used

## Description

Azure Network Security Groups (NSGs) permitting inbound traffic on uncommon ports pose a significant security risk. Ports excluded from this rule are 20, 21, 22, 23, 25, 53, 80, 135, 137, 138, 443, 445, 1433, 1434, 3306, 3389, 4333, 5432, 5500 and 5900. These open ports create attack surfaces for malicious actors. NSGs control network traffic to and from Azure resources like Virtual Machines. A misconfiguration allowing all traffic on non-standard ports exposes the Virtual Machine to various attacks, including unauthorized access, data breaches, and malware infections. Restricting access to only necessary ports and IP addresses minimizes this risk. The impact of this misconfiguration is potentially severe, ranging from unauthorized access to complete system compromise. A well-defined and restrictive NSG rule set ensures that only legitimate traffic reaches the Virtual Machine. This reduces the attack surface and strengthens the overall security posture. Implement a least-privilege approach to NSG rules. Explicitly define allowed ports and IP addresses, limiting access to only trusted sources. Regularly review and update NSG rules to reflect changes in application requirements and security best practices. Prioritize using trusted IP addresses within the NSG rules.

## Remediation

[shared B0256]
