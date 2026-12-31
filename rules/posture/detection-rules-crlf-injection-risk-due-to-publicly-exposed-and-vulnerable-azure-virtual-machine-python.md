# CRLF Injection risk due to publicly exposed and vulnerable Azure Virtual Machine [Python, CVE-2020-26137]
Sev: Medium
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001206
FType: CRLF Injection risk due to publicly exposed and vulnerable Azure Virtual Machine [Python, CVE-2020-26137]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/crlf-injection-risk-due-to-publicly-exposed-and-vulnerable-azure-virtual-machine-python

## Description

Publicly exposed Azure Virtual Machines running vulnerable Python applications (CVE-2020-26137) are susceptible to CRLF injection attacks. Attackers could exploit this attack path by injecting CRLF sequences into application inputs, potentially redirecting users to malicious sites or manipulating session data. This risk is amplified by the public exposure of the Virtual Machine, increasing its accessibility to malicious actors. Mitigation involves patching the vulnerable Python application to address CVE-2020-26137. Regular vulnerability scanning and patching are crucial best practices to prevent similar exposures. Restricting network access to the Virtual Machine to only necessary IP addresses further reduces the attack surface. To immediately break the attack chain, apply the necessary security updates to remediate CVE-2020-26137. Simultaneously, restrict network access to the Virtual Machine, removing public exposure. Implement robust input validation within the application to prevent future CRLF injection attempts.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2020-26137 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2020-26137
