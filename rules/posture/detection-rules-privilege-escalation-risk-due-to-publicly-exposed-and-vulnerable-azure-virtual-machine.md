# Privilege escalation risk due to publicly exposed and vulnerable Azure Virtual Machine [Kubernetes, CVE-2022-2385]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001095
FType: Privilege escalation risk due to publicly exposed and vulnerable Azure Virtual Machine [Kubernetes, CVE-2022-2385]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-risk-due-to-publicly-exposed-and-vulnerable-azure-virtual-machine

## Description

Publicly exposed Azure Virtual Machines running Kubernetes with the CVE-2022-2385 vulnerability pose a significant privilege escalation risk. Attackers can exploit this weakness to gain unauthorized access and control of the system. Exploitation involves attackers scanning for publicly accessible VMs and leveraging the CVE-2022-2385 flaw. Successful exploitation grants elevated privileges, enabling data theft, system manipulation, or further lateral movement within the cloud environment. This jeopardizes data confidentiality, integrity, and availability. Mitigation involves promptly patching the vulnerable Kubernetes components with the latest security updates. Restricting network access to the VMs using Network Security Groups (NSGs) or similar mechanisms, to only authorized IP addresses or ranges, is crucial to reduce the attack surface. Immediately patch the affected VMs with the necessary security updates. Implement robust network access controls to limit public exposure. Regularly scan for vulnerabilities and apply patches promptly to prevent future exploitation.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-2385 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-2385
