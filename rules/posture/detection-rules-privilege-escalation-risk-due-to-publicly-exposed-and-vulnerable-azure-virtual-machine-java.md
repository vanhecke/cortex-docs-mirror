# Privilege escalation risk due to publicly exposed and vulnerable Azure Virtual Machine [Java Spring Framework, CVE-2021-22118]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001222
FType: Privilege escalation risk due to publicly exposed and vulnerable Azure Virtual Machine [Java Spring Framework, CVE-2021-22118]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-risk-due-to-publicly-exposed-and-vulnerable-azure-virtual-machine-java

## Description

Publicly accessible Azure Virtual Machines with the Java Spring Framework vulnerability (CVE-2021-22118) pose a significant privilege escalation risk. Attackers can exploit this vulnerability to gain unauthorized access and control of the system. Malicious actors could leverage the public exposure to scan for and exploit CVE-2021-22118. Successful exploitation grants elevated privileges, potentially leading to data breaches, system compromise, and further lateral movement within the network. Mitigation involves promptly patching the Java Spring Framework vulnerability on the affected virtual machine. Ensure 'network security group' rules restrict public access to only necessary ports. Regularly scanning for vulnerabilities is crucial. Immediately patch the Java Spring Framework to address CVE-2021-22118. Restrict public access using appropriate 'network security group' rules. Implement a robust vulnerability management program to prevent future occurrences.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2021-22118 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2021-22118
