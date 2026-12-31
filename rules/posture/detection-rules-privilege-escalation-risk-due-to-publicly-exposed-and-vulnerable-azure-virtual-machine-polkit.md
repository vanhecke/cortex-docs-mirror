# Privilege Escalation risk due to publicly exposed and vulnerable Azure Virtual Machine [Polkit, CVE-2021-4034]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001100
FType: Privilege Escalation risk due to publicly exposed and vulnerable Azure Virtual Machine [Polkit, CVE-2021-4034]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-risk-due-to-publicly-exposed-and-vulnerable-azure-virtual-machine-polkit

## Description

Publicly exposed Azure Virtual Machines with the Polkit vulnerability (CVE-2021-4034) pose a significant privilege escalation risk. Attackers can exploit this vulnerability to gain unauthorized elevated access, potentially leading to data breaches or system compromise. Attackers could scan for publicly accessible VMs and leverage the Polkit vulnerability (CVE-2021-4034) to escalate privileges. Successful exploitation grants attackers complete control, enabling data theft, malware deployment, or further lateral movement within the environment. Mitigation involves patching the affected VMs with the latest security updates addressing CVE-2021-4034. This is crucial to eliminate the vulnerability's exploitable surface. Additionally, ensure that Azure Network Security Groups properly restrict inbound access to only necessary ports and IP addresses, preventing unauthorized access to the VM. Immediately patch the affected VMs and restrict network access using 'Network Security Group' rules. Implement robust vulnerability management practices and regularly scan for and address public exposure of your Azure resources.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2021-4034 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2021-4034
