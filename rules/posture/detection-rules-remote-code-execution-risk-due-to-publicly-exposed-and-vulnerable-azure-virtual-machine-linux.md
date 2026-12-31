# Remote code execution risk due to publicly exposed and vulnerable Azure Virtual Machine [Linux Kernel, CVE-2022-47939]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001096
FType: Remote code execution risk due to publicly exposed and vulnerable Azure Virtual Machine [Linux Kernel, CVE-2022-47939]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-vulnerable-azure-virtual-machine-linux

## Description

Publicly accessible Azure Virtual Machines (VMs) with the Linux kernel vulnerability CVE-2022-47939 are susceptible to remote code execution. This poses a significant risk of unauthorized access, data breaches, and system compromise. Attackers can exploit this vulnerability by sending malicious network traffic to the exposed VM. Successful exploitation grants them complete control, potentially enabling data exfiltration, malware deployment, or further lateral movement within the organization's infrastructure. The public exposure significantly increases the attack surface and ease of compromise. Mitigation involves immediately patching the vulnerable Linux kernel with the appropriate security update. This eliminates the vulnerability and prevents attackers from exploiting the flaw. Regular security patching and vulnerability scanning are crucial best practices. Restrict network access to the VM, using Network Security Groups or similar mechanisms, to limit exposure only to necessary sources. Immediately apply the kernel patch and verify its successful deployment to prevent exploitation. Regularly update the VM's operating system and applications.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-47939 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-47939
