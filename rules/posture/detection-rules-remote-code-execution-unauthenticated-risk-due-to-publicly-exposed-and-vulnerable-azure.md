# Remote Code Execution (Unauthenticated) risk due to publicly exposed and vulnerable Azure Virtual Machine (Apache HugeGraph-Server, CVE-2024-27348)
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001396
FType: Remote Code Execution (Unauthenticated) risk due to publicly exposed and vulnerable Azure Virtual Machine (Apache HugeGraph-Server, CVE-2024-27348)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-unauthenticated-risk-due-to-publicly-exposed-and-vulnerable-azure

## Description

Publicly exposed Azure Virtual Machines running vulnerable Apache HugeGraph-Server versions (prior to 1.3.0) are susceptible to Remote Code Execution (RCE) via CVE-2024-27348, allowing attackers to gain complete control. This vulnerability stems from insufficient input sanitization, enabling attackers to inject malicious Groovy code. Attackers can exploit this unauthenticated RCE vulnerability by sending crafted requests to the publicly accessible Azure VM running the vulnerable Apache HugeGraph-Server. Successful exploitation grants complete control of the compromised VM, potentially enabling lateral movement within the organization's network. This poses a significant risk of data breaches, service disruptions, and reputational damage. Mitigate this risk by updating Apache HugeGraph-Server to version 1.3.0 or later. This addresses the underlying vulnerability, preventing attackers from injecting malicious code. Furthermore, ensure that the Azure VM is not publicly accessible unless absolutely necessary. Restrict network access using Network Security Groups (NSGs) or similar mechanisms. Immediately update Apache HugeGraph-Server to version 1.3.0 or later on affected VMs. Restrict network access to the VM to only authorized internal IP addresses. Regularly scan for vulnerabilities and implement strong network security practices.

## Remediation

[Internet Exposure] Restrict Internet exposure of reported Virtual machines based on your business requirement by modifying Network security group rules to the trusted IP address To modify Network security group rules, Sign in to Azure Portal Select 'All services' Select 'Virtual Machines' under Compute Identify the Virtual machine that you want to restrict access to Internet Under 'Settings' click on 'Networking' In 'Inbound port rules' section, select the rule that allow Internet access (0.0.0.0/0) to the trusted IP address Refer following link for detailed steps to modify Network security group rules, https://learn.microsoft.com/en-us/azure/virtual-network/manage-network-security-group?tabs=network-security-group-portal#change-a-security-rule NOTE: When modifying Network security group rules, make sure that you don't lock yourself out of the instances. Always have a rule that allows you to access them for management purposes. [Vulnerability] To patch or update the vulnerable software refer to https://nvd.nist.gov/vuln/detail/CVE-2024-27348
