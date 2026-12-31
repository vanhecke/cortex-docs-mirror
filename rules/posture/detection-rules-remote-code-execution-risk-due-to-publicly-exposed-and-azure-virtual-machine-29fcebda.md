# Remote code execution risk due to publicly exposed and vulnerable Azure Virtual Machine (Apache ActiveMQ, CVE-2023-46604)
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001325
FType: Remote code execution risk due to publicly exposed and vulnerable Azure Virtual Machine (Apache ActiveMQ, CVE-2023-46604)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-azure-virtual-machine-29fcebda

## Description

Publicly exposed Azure Virtual Machines running vulnerable Apache ActiveMQ (CVE-2023-46604) pose a significant remote code execution risk. Attackers can exploit this vulnerability to gain unauthorized access and control of the affected system. Exploitation happens when an attacker leverages the CVE-2023-46604 flaw in ActiveMQ to execute malicious code. A publicly accessible VM increases the attack surface, making it easier for threat actors to compromise the machine and potentially access sensitive data or move laterally within the network. This leads to data breaches, service disruptions, and reputational damage. Mitigation involves immediately patching the Apache ActiveMQ application to address CVE-2023-46604. Restricting network access to the VM, ensuring only authorized traffic can reach it, is crucial. Regular vulnerability scanning and patching are essential best practices. To avoid future occurrences, enforce least privilege access, regularly update software, and implement robust network security controls like firewalls and intrusion detection systems. Prioritize patching vulnerable applications and promptly remediate security findings.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2023-46604 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2023-46604
