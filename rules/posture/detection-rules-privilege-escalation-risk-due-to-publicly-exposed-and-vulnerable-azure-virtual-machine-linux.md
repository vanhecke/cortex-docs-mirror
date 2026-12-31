# Privilege escalation risk due to publicly exposed and vulnerable Azure Virtual Machine [Linux Kernel, CVE-2022-0847]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001103
FType: Privilege escalation risk due to publicly exposed and vulnerable Azure Virtual Machine [Linux Kernel, CVE-2022-0847]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-risk-due-to-publicly-exposed-and-vulnerable-azure-virtual-machine-linux

## Description

Publicly accessible Azure Virtual Machines with the Linux kernel vulnerability CVE-2022-0847 pose a significant privilege escalation risk. Attackers can exploit this vulnerability to gain unauthorized elevated privileges on the affected VMs. Attackers might scan for publicly exposed VMs and leverage automated tools to exploit CVE-2022-0847. Successful exploitation grants them elevated access, potentially leading to data breaches, system compromise, and further lateral movement within the cloud environment. Mitigate this risk by immediately patching the vulnerable kernel version with the latest security updates. Restrict network access to the VM, ensuring it's only accessible from authorized networks and IP addresses using Network Security Groups 'Deny' rules. Implementing a robust vulnerability management program is crucial for proactive identification and remediation. To prevent future occurrences, enforce least privilege access, regularly scan for vulnerabilities, and promptly apply security updates. Restrict public access to Azure VMs unless absolutely necessary and utilize robust monitoring to detect suspicious activity.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-0847 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-0847
