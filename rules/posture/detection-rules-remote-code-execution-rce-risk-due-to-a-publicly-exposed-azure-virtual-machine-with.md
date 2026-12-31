# Remote code execution (RCE) risk due to a publicly exposed Azure Virtual Machine with Spring4Shell vulnerability
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001015
FType: Remote code execution (RCE) risk due to a publicly exposed Azure Virtual Machine with Spring4Shell vulnerability
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-rce-risk-due-to-a-publicly-exposed-azure-virtual-machine-with

## Description

Publicly exposed Azure Virtual Machines with the Spring4Shell vulnerability (CVE-2022-22965 and CVE-2022-22963) pose a significant risk of remote code execution (RCE). Attackers could exploit this vulnerability by leveraging the publicly accessible web server pathway. Successful exploitation allows arbitrary code execution on the affected Azure Virtual Machine, compromising data confidentiality, integrity, and availability. This risk is amplified by the machine's public exposure, making it easily accessible to malicious actors. Mitigation involves immediately patching the Spring4Shell vulnerability on all affected Azure Virtual Machines. Prioritize updating the Spring framework to a version that addresses these CVEs. This eliminates the vulnerability's attack vector, significantly reducing the RCE risk. To prevent future occurrences, implement robust network segmentation and access control policies. Regularly scan for and patch vulnerabilities, and ensure proper network configuration to prevent public exposure of critical Azure Virtual Machines. Implement a strong security posture to minimize the attack surface.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-22963 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-22963 https://nvd.nist.gov/vuln/detail/CVE-2022-22965
