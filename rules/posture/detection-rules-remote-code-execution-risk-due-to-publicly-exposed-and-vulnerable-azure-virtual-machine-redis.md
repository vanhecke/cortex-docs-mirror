# Remote code execution risk due to publicly exposed and vulnerable Azure Virtual Machine (Redis Servers in Debian Linux, CVE-2022-0543)
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001349
FType: Remote code execution risk due to publicly exposed and vulnerable Azure Virtual Machine (Redis Servers in Debian Linux, CVE-2022-0543)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-vulnerable-azure-virtual-machine-redis

## Description

Publicly exposed Azure Virtual Machines running vulnerable Redis servers (Debian Linux, CVE-2022-0543) pose a significant remote code execution risk. Attackers can exploit this vulnerability to gain unauthorized access and control. Exploitation involves attackers scanning for publicly accessible VMs with the vulnerable Redis server. Successful exploitation grants complete control, enabling data theft, privilege escalation, and lateral movement within the organization's infrastructure. This compromises confidentiality, integrity, and availability. Mitigate this risk by immediately patching the vulnerable Redis servers with the latest security updates. Ensure all network security groups correctly restrict inbound access to only authorized sources. Regular vulnerability scanning and penetration testing are crucial for proactive risk management. To prevent future occurrences, implement robust network segmentation, regularly update all software, and enforce the principle of least privilege. Immediately revoke unnecessary public network access for the affected VMs and ensure strong access controls.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-0543 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-0543
