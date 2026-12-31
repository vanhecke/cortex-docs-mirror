# Remote code execution risk due to publicly exposed and vulnerable Azure Virtual Machine (OpenSSH, CVE-2023-38408)
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001322
FType: Remote code execution risk due to publicly exposed and vulnerable Azure Virtual Machine (OpenSSH, CVE-2023-38408)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-azure-virtual-machine-bcbfeed8

## Description

Publicly exposed Azure Virtual Machines with vulnerable OpenSSH (CVE-2023-38408) pose a significant remote code execution risk. Attackers can exploit this vulnerability to gain unauthorized access and control of the system. Exploitation involves attackers scanning for publicly accessible VMs with the vulnerable OpenSSH version. Successful exploitation grants complete system control, enabling data theft, privilege escalation, and lateral movement to compromise other resources within the environment. This compromises confidentiality, integrity, and availability. Mitigation involves patching the vulnerable OpenSSH version to address CVE-2023-38408. Regular patching and vulnerability scanning are crucial best practices. Restricting network access to the VM using network security groups ('NSG') or similar mechanisms prevents unauthorized access, reducing the attack surface. Immediately patch the vulnerable OpenSSH version. Implement and regularly update a robust vulnerability management program. Ensure all Azure VMs are appropriately secured using network segmentation and implement principle of least privilege.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2023-38408 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2023-38408
