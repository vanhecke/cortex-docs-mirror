# Privilege Escalation risk due to publicly exposed and vulnerable Azure Virtual Machine [OpenSSL, CVE-2022-3786]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001099
FType: Privilege Escalation risk due to publicly exposed and vulnerable Azure Virtual Machine [OpenSSL, CVE-2022-3786]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-risk-due-to-publicly-exposed-and-azure-virtual-machine-24a955e9

## Description

Publicly accessible Azure Virtual Machines with the OpenSSL vulnerability (CVE-2022-3786) pose a significant privilege escalation risk. An attacker could exploit this vulnerability to gain unauthorized elevated access. Attackers can scan for publicly exposed VMs and exploit the known vulnerability in OpenSSL. Successful exploitation grants the attacker 'administrator' privileges, enabling data breaches, system manipulation, and lateral movement within the Azure environment. Mitigate this risk by immediately patching the affected VMs with the latest OpenSSL updates. This removes the vulnerability, preventing attackers from exploiting it to escalate privileges. Prioritize applying security updates promptly and regularly. Restrict public network access to your Azure VMs. Implement network segmentation and only allow necessary inbound traffic. Regularly review and update your security policies to prevent future vulnerabilities from being exploited.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-3786 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-3786
