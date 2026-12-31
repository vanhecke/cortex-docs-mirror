# Command injection risk due to publicly exposed and vulnerable Azure Virtual Machine (Apache Spark, CVE-2022-33891)
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001343
FType: Command injection risk due to publicly exposed and vulnerable Azure Virtual Machine (Apache Spark, CVE-2022-33891)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/command-injection-risk-due-to-publicly-exposed-and-vulnerable-azure-virtual-machine-apache

## Description

Publicly exposed Azure Virtual Machines running Apache Spark with the CVE-2022-33891 command injection vulnerability pose a significant security risk. Attackers can exploit this attack path to execute arbitrary commands, leading to system compromise and data breaches. Attackers could exploit this attack path by sending malicious commands to the publicly accessible Apache Spark instance. This could allow them to gain unauthorized access to the Azure Virtual Machine, potentially leading to data exfiltration, system control, and lateral movement within the organization's infrastructure. The public exposure significantly increases the likelihood of successful exploitation. Mitigate this risk by immediately patching the Apache Spark instances to address CVE-2022-33891. This eliminates the vulnerability and prevents attackers from injecting malicious commands. Additionally, ensure the Azure Virtual Machine is not publicly accessible unless absolutely necessary, using network segmentation and access controls. To break this attack chain, promptly apply the security patch for CVE-2022-33891. Restrict network access to the Azure Virtual Machine, removing public exposure. Regularly scan for vulnerabilities and maintain up-to-date security configurations.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-33891 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-33891
