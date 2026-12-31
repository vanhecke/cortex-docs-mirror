# Denial of Service (DoS) risk due to publicly exposed and vulnerable Azure Virtual Machine [Python, CVE-2021-20270]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001207
FType: Denial of Service (DoS) risk due to publicly exposed and vulnerable Azure Virtual Machine [Python, CVE-2021-20270]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/denial-of-service-dos-risk-due-to-publicly-exposed-and-vulnerable-azure-virtual-machine

## Description

Publicly exposed Azure Virtual Machines running vulnerable Python applications (CVE-2021-20270) pose a significant Denial of Service (DoS) risk. Attackers can exploit this vulnerability to render the machine unresponsive, impacting service availability. A successful attack involves an attacker scanning for publicly accessible VMs running vulnerable Python versions. Exploiting CVE-2021-20270 allows them to send malicious requests, overwhelming the VM's resources and causing a DoS condition. This compromises the availability of services hosted on the affected VM. Mitigation involves immediately patching the vulnerable Python application to the latest version. This addresses the underlying vulnerability, preventing attackers from exploiting CVE-2021-20270. Furthermore, ensure the VM is not publicly accessible unless absolutely necessary. Restrict network access using Network Security Groups or similar controls. To prevent future occurrences, regularly update all software components on your Azure VMs. Implement robust network segmentation and access controls. Continuously monitor for newly discovered vulnerabilities and proactively patch them. Regular security scanning and penetration testing also help identify and mitigate potential risks.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2021-20270 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2021-20270
