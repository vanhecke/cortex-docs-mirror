# Remote code execution risk due to publicly exposed and vulnerable Azure Virtual Machine [ClamAV, CVE-2023-20032]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001097
FType: Remote code execution risk due to publicly exposed and vulnerable Azure Virtual Machine [ClamAV, CVE-2023-20032]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-vulnerable-azure-virtual-machine-clamav

## Description

Publicly accessible Azure Virtual Machines with the ClamAV vulnerability (CVE-2023-20032) risk remote code execution. This allows attackers to execute arbitrary code, potentially leading to data breaches or system compromise. Attackers can exploit this vulnerability by sending malicious requests to the publicly exposed VM. Successful exploitation grants them complete control, enabling data theft, malware deployment, or further network compromise. The public accessibility significantly increases the likelihood of successful exploitation. Mitigation involves promptly patching the ClamAV software to address CVE-2023-20032. Ensure the VM's operating system is also up-to-date. Regularly scanning for vulnerabilities and implementing strong network security controls, such as firewalls and intrusion detection systems, are crucial. Restrict network access to the VM using 'Network Security Groups' or other access controls. Immediately patch the affected VM with the latest ClamAV update. Review and restrict network access to only authorized IP addresses or subnets. Implement a robust vulnerability management program to proactively identify and remediate security weaknesses.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2023-20032 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2023-20032
