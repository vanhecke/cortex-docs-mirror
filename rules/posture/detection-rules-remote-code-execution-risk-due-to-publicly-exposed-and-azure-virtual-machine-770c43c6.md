# Remote code execution risk due to publicly exposed and vulnerable Azure Virtual Machine (Atlassian Confluence Server/Data Center, CVE-2022-26134)
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001316
FType: Remote code execution risk due to publicly exposed and vulnerable Azure Virtual Machine (Atlassian Confluence Server/Data Center, CVE-2022-26134)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-azure-virtual-machine-770c43c6

## Description

Publicly exposed Azure Virtual Machines running vulnerable Atlassian Confluence Server/Data Center instances (CVE-2022-26134) risk remote code execution. Attackers can exploit this vulnerability to gain unauthorized access. Attackers might scan for publicly accessible VMs running vulnerable Confluence instances. Successful exploitation grants complete control, enabling data theft, privilege escalation, and lateral movement within the network. This compromises sensitive information and disrupts operations. Mitigation involves immediately patching the Confluence Server/Data Center application to address CVE-2022-26134. Restrict network access to the VM using network security groups, only allowing necessary traffic. Regularly update all software and apply security patches. To prevent future occurrences, implement robust vulnerability scanning and patching processes. Utilize a network segmentation strategy and regularly review and update permissions. Restrict public access to only essential services.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-26134 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-26134
