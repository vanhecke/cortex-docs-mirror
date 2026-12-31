# Privilege escalation risk due to publicly exposed and vulnerable Azure Virtual Machine [OpenSSL, CVE-2022-3602]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001104
FType: Privilege escalation risk due to publicly exposed and vulnerable Azure Virtual Machine [OpenSSL, CVE-2022-3602]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-risk-due-to-publicly-exposed-and-azure-virtual-machine-7eddf97f

## Description

Publicly exposed Azure Virtual Machines with the OpenSSL vulnerability (CVE-2022-3602) pose a significant privilege escalation risk. Attackers could exploit this attack path by leveraging the publicly accessible nature of the Virtual Machine and the known vulnerability in OpenSSL. Successful exploitation grants unauthorized elevated access, potentially leading to data breaches or system compromise. Mitigate this risk by immediately patching the OpenSSL vulnerability (CVE-2022-3602) on all affected Azure Virtual Machines. Ensure all systems are updated with the latest security patches to prevent exploitation. Restrict network access to these Virtual Machines, limiting exposure to only necessary traffic. To prevent future occurrences, implement robust vulnerability management practices. Regularly scan for and remediate vulnerabilities. Employ network segmentation and restrict public access to only essential services. Regularly review and update security configurations.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-3602 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-3602
