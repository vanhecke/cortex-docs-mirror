# Remote code execution risk due to publicly exposed and vulnerable Azure Virtual Machine (XZ Utils Backdoor, CVE-2024-3094)
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001356
FType: Remote code execution risk due to publicly exposed and vulnerable Azure Virtual Machine (XZ Utils Backdoor, CVE-2024-3094)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-vulnerable-azure-virtual-machine-xz

## Description

Publicly exposed Azure Virtual Machines with the XZ Utils backdoor (CVE-2024-3094) pose a significant remote code execution risk. Attackers can exploit this vulnerability by leveraging the publicly accessible SSH port to bypass authentication and execute arbitrary code. Successful exploitation grants complete control over the compromised VM, potentially leading to data exfiltration, further lateral movement within the network, and complete system compromise. The CVSS score of 10.0 highlights the severity of this risk. Mitigation involves immediately patching vulnerable XZ Utils installations to version 5.6.2 or later. Restricting network access to the affected VMs, only allowing necessary inbound traffic through firewalls, is crucial. Regular security scans and vulnerability assessments help identify and address potential weaknesses proactively. To prevent future occurrences, enforce strict network segmentation, implement least privilege access controls, and routinely update all software packages. Regular security assessments and penetration testing can identify and remediate similar exposures before exploitation.

## Remediation

[Internet Exposure] Restrict Internet exposure of reported Virtual machines based on your business requirement by modifying Network security group rules to the trusted IP address. To modify Network security group rules, Sign in to Azure Portal Select 'All services' Select 'Virtual Machines' under Compute Identify the Virtual machine that you want to restrict access to Internet Under 'Settings' click on 'Networking' In 'Inbound port rules' section, select the rule that allow Internet access (0.0.0.0/0) to the trusted IP address Refer to the following link for detailed steps to modify Network security group rules, https://learn.microsoft.com/en-us/azure/virtual-network/manage-network-security-group?tabs=network-security-group-portal#change-a-security-rule NOTE: When modifying Network security group rules, make sure that you don't lock yourself out of the instances. Always have a rule that allows you to access them for management purposes. [Vulnerability] To patch or update vulnerable Software for Version 5.6.0 to 5.6.1 Refer below given URL to obtain more details on the vulnerability and fix, https://nvd.nist.gov/vuln/detail/CVE-2024-3094
