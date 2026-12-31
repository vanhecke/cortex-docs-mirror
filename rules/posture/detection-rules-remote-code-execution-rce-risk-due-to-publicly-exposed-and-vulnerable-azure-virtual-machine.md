# Remote Code Execution (RCE) risk due to publicly exposed and vulnerable Azure Virtual Machine [Node.js, CVE-2021-21315]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001204
FType: Remote Code Execution (RCE) risk due to publicly exposed and vulnerable Azure Virtual Machine [Node.js, CVE-2021-21315]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-rce-risk-due-to-publicly-exposed-and-vulnerable-azure-virtual-machine

## Description

Publicly accessible Azure Virtual Machines running vulnerable Node.js applications (CVE-2021-21315) pose a significant Remote Code Execution (RCE) risk. Attackers can exploit this vulnerability to gain unauthorized access and control of the affected VMs. An attacker could leverage the publicly exposed VM and exploit the 'CVE-2021-21315' vulnerability in the Node.js application. Successful exploitation allows arbitrary command execution on the host operating system, potentially leading to data breaches, system compromise, and further lateral movement within the network. Mitigation involves immediately patching the vulnerable Node.js application to address CVE-2021-21315. Restricting network access to the VM by configuring appropriate network security groups (NSGs) or deploying a web application firewall (WAF) is crucial to prevent unauthorized external access. To prevent future occurrences, enforce a robust patching strategy and regularly scan for vulnerabilities. Implement least privilege access controls, and promptly remediate identified vulnerabilities. Regular security assessments and penetration testing are vital.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2021-21315 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2021-21315
