# Remote code execution risk due to publicly exposed and vulnerable Azure Virtual Machine (ReportLab, CVE-2023-33733)
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001328
FType: Remote code execution risk due to publicly exposed and vulnerable Azure Virtual Machine (ReportLab, CVE-2023-33733)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-azure-virtual-machine-23bf9699

## Description

Publicly exposed Azure Virtual Machines with the ReportLab vulnerability (CVE-2023-33733) pose a significant remote code execution risk. Attackers can exploit this vulnerability to gain unauthorized access and control of the system. Compromise occurs when an attacker discovers a publicly accessible VM with the unpatched ReportLab vulnerability. Successful exploitation grants complete control, enabling data exfiltration, lateral movement within the network, and further attacks. This exposes sensitive data and disrupts operations. Mitigate this risk by immediately patching the ReportLab vulnerability on the affected VM. Ensure all necessary security updates are applied promptly. Regular vulnerability scanning and patching are crucial best practices. Prevent future occurrences by implementing network segmentation, restricting public access to only essential resources, and enforcing a robust patching schedule. Prioritize patching known vulnerabilities like CVE-2023-33733 and regularly review network security configurations.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2023-33733 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2023-33733
