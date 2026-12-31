# Remote code execution risk due to publicly exposed and vulnerable Azure Virtual Machine (Microsoft Message Queuing (MSMQ), CVE-2023-21554)
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001337
FType: Remote code execution risk due to publicly exposed and vulnerable Azure Virtual Machine (Microsoft Message Queuing (MSMQ), CVE-2023-21554)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-azure-virtual-machine-743358f5

## Description

Publicly exposed Azure Virtual Machines with vulnerable Microsoft Message Queuing (MSMQ) instances (CVE-2023-21554) pose a significant remote code execution risk. Attackers can exploit this vulnerability to gain unauthorized access and control of the affected machine. Exploitation involves attackers scanning for publicly accessible VMs running vulnerable MSMQ versions. Successful exploitation grants the attacker 'Write' access, enabling arbitrary code execution. This compromises the VM's integrity and confidentiality, potentially leading to data breaches and lateral movement within the organization's network. Mitigation involves patching vulnerable MSMQ instances to the latest version. Restricting network access to the VM, through network segmentation or security groups with only necessary inbound rules, is also critical. Regularly scanning for vulnerabilities and promptly addressing them is a best practice. Immediately patch the vulnerable MSMQ instances. Implement network access controls to limit inbound traffic to only necessary ports and sources. Regularly scan for vulnerabilities using automated tools and enforce a strict patching schedule.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2023-21554 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2023-21554
