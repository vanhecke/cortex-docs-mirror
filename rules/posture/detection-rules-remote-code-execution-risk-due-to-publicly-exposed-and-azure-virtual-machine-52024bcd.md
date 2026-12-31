# Remote code execution risk due to publicly exposed and vulnerable Azure Virtual Machine [Apache, CVE-2022-42889]
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001102
FType: Remote code execution risk due to publicly exposed and vulnerable Azure Virtual Machine [Apache, CVE-2022-42889]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-azure-virtual-machine-52024bcd

## Description

Publicly accessible Azure Virtual Machines with the Apache vulnerability (CVE-2022-42889) allow attackers to execute arbitrary code. This poses a significant risk of data breaches, system compromise, and unauthorized access. Attackers can exploit the publicly exposed VM's vulnerability by sending malicious requests, gaining 'write' access to execute arbitrary code. Successful exploitation allows complete control over the system, leading to data theft, malware deployment, or further lateral movement within the organization's network. Mitigation involves immediately patching the Apache web server with the latest security updates to address CVE-2022-42889. Ensure network security groups are configured correctly to restrict public access to only essential ports and services. Regular security scanning and vulnerability assessments are crucial to identify and remediate such exposures promptly. To prevent future occurrences, enforce strict access control policies, regularly update all software, and conduct regular security assessments. Restrict public access to the minimum required and implement strong authentication and authorization mechanisms. Prioritize patching known vulnerabilities promptly.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-42889 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-42889
