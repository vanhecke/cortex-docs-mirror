# Command execution risk due to publicly exposed and vulnerable Azure Virtual Machine (Apache RocketMQ, CVE-2023-33246)
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001340
FType: Command execution risk due to publicly exposed and vulnerable Azure Virtual Machine (Apache RocketMQ, CVE-2023-33246)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/command-execution-risk-due-to-publicly-exposed-and-vulnerable-azure-virtual-machine-apache

## Description

Publicly exposed Azure Virtual Machines running vulnerable Apache RocketMQ (CVE-2023-33246) pose a significant command execution risk. Attackers can exploit this vulnerability to execute arbitrary commands, leading to system compromise and data breaches. Attackers could exploit this attack path by leveraging the publicly accessible nature of the Azure Virtual Machine and the vulnerability in Apache RocketMQ. This allows them to execute commands on the host operating system, potentially gaining complete control and accessing sensitive data. This risk escalates the potential for data breaches, system compromise, and lateral movement to other resources within the environment. Mitigate this risk by immediately patching the Apache RocketMQ instances to address CVE-2023-33246. Ensure the Azure Virtual Machine is properly secured, restricting network access to only authorized sources. Employ robust security monitoring to detect suspicious activities. To avoid this risk, promptly apply the necessary security patches. Restrict network access to the Azure Virtual Machine using Network Security Groups (NSGs) and implement strong access controls. Regularly scan for vulnerabilities and actively monitor for suspicious activities.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2023-33246 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2023-33246
