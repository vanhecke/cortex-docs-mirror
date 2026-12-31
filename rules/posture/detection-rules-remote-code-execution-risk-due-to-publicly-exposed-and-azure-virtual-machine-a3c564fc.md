# Remote code execution risk due to publicly exposed and vulnerable Azure Virtual Machine (Apache Submarine, CVE-2023-46302)
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001331
FType: Remote code execution risk due to publicly exposed and vulnerable Azure Virtual Machine (Apache Submarine, CVE-2023-46302)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-azure-virtual-machine-a3c564fc

## Description

Publicly accessible Azure Virtual Machines running vulnerable Apache Submarine instances (CVE-2023-46302) pose a significant remote code execution risk. Attackers can exploit this vulnerability to gain complete control of the affected machine. Exploitation involves attackers scanning for publicly exposed VMs and leveraging the CVE-2023-46302 flaw. Successful exploitation grants complete host control, enabling data exfiltration, privilege escalation, and lateral movement within the network, leading to substantial data loss and reputational damage. Mitigation requires promptly patching the Apache Submarine instances to the latest version. Ensure all network security groups (NSGs) are configured correctly to restrict public access to only necessary ports and services. Regularly review and update security policies. Immediately patch vulnerable Apache Submarine instances. Restrict public access to the VM using NSGs and implement robust vulnerability scanning and patching processes to prevent future occurrences. Employ principle of least privilege.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2023-46302 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2023-46302
