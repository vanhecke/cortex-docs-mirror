# Stored Cross Site scripting risk due to publicly exposed and vulnerable Azure Virtual Machine [Jenkins, CVE-2023-27898]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001101
FType: Stored Cross Site scripting risk due to publicly exposed and vulnerable Azure Virtual Machine [Jenkins, CVE-2023-27898]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/stored-cross-site-scripting-risk-due-to-publicly-exposed-and-vulnerable-azure-virtual-machine

## Description

Publicly exposed Azure Virtual Machines with the Jenkins stored cross-site scripting vulnerability (CVE-2023-27898) pose a significant security risk. Attackers could exploit this attack path by injecting malicious scripts into vulnerable web applications hosted on these exposed Virtual Machines. This allows attackers to steal user data, hijack sessions, and potentially gain control of the system. The public exposure significantly increases the attack surface. Mitigation involves immediately patching the Jenkins application to address CVE-2023-27898. This eliminates the vulnerability and prevents script injection. Restricting network access to the Azure Virtual Machine, using Network Security Groups, is crucial to reduce its attack surface. To prevent future occurrences, implement a robust vulnerability management program. Regularly scan for vulnerabilities, promptly patch identified issues, and employ strong input validation in web applications. Restrict public access to only essential services.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2023-27898 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2023-27898
