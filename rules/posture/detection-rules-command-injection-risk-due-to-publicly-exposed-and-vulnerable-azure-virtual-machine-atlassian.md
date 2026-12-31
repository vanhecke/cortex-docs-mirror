# Command injection risk due to publicly exposed and vulnerable Azure Virtual Machine (Atlassian Bitbucket Server and Data Center, CVE-2022-36804)
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001319
FType: Command injection risk due to publicly exposed and vulnerable Azure Virtual Machine (Atlassian Bitbucket Server and Data Center, CVE-2022-36804)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/command-injection-risk-due-to-publicly-exposed-and-vulnerable-azure-virtual-machine-atlassian

## Description

Publicly exposed Azure Virtual Machines running Atlassian Bitbucket Server and Data Center with the CVE-2022-36804 command injection vulnerability pose a significant security risk. Attackers could exploit this attack path by sending malicious commands to the vulnerable application via a public interface. Successful exploitation grants attackers complete control of the Azure Virtual Machine, enabling data breaches, lateral movement to other systems, and privilege escalation. This compromises sensitive data and exposes the organization to reputational damage and financial losses. Mitigate this risk by immediately patching the Atlassian Bitbucket Server and Data Center application to address CVE-2022-36804. Restrict network access to the Azure Virtual Machine, allowing only necessary connections through a firewall or virtual network. Regularly scan for vulnerabilities and implement robust intrusion detection systems. To break the attack chain, promptly apply the security patch. Restrict public access to the Azure Virtual Machine. Regularly update the application and the operating system, and employ a vulnerability scanner for proactive threat detection.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-36804 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-36804
