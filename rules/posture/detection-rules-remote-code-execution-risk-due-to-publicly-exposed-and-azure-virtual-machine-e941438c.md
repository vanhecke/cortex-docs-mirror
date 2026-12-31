# Remote code execution risk due to publicly exposed and vulnerable Azure Virtual Machine (Apache Log4j, CVE-2021-44832)
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001334
FType: Remote code execution risk due to publicly exposed and vulnerable Azure Virtual Machine (Apache Log4j, CVE-2021-44832)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-azure-virtual-machine-e941438c

## Description

Publicly exposed Azure Virtual Machines with the Apache Log4j vulnerability (CVE-2021-44832) pose a significant remote code execution risk. Attackers can exploit this vulnerability by sending specially crafted network requests to the exposed VM. Successful exploitation grants complete control, enabling data theft, privilege escalation, and lateral movement within the organization's infrastructure. This compromises confidentiality, integrity, and availability. Mitigation involves promptly patching the affected VMs with the latest security updates. This addresses the underlying vulnerability, preventing exploitation. Network segmentation and restricting inbound network access to only essential ports and protocols also minimizes the attack surface. To avoid future occurrences, regularly scan for vulnerabilities, implement robust change management processes, and enforce least privilege access permissions. Immediately patch the vulnerable VMs and restrict public access.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2021-44832 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2021-44832
