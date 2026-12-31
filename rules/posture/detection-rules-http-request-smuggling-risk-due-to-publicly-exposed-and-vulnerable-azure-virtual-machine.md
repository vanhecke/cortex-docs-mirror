# HTTP request smuggling risk due to publicly exposed and vulnerable Azure Virtual Machine [HAProxy, CVE-2023-25725]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001098
FType: HTTP request smuggling risk due to publicly exposed and vulnerable Azure Virtual Machine [HAProxy, CVE-2023-25725]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/http-request-smuggling-risk-due-to-publicly-exposed-and-vulnerable-azure-virtual-machine

## Description

Publicly exposed Azure Virtual Machines running vulnerable HAProxy instances (CVE-2023-25725) risk HTTP request smuggling attacks. Attackers can exploit this vulnerability to inject malicious requests, bypassing security controls and potentially gaining unauthorized access. Attackers may craft specially formatted HTTP requests that manipulate the application's interpretation of the request, allowing them to smuggle additional commands or data. This can lead to session hijacking, data breaches, or server-side request forgery (SSRF) attacks. The public exposure significantly increases the attack surface. Mitigate this risk by immediately patching the HAProxy instances with the security updates addressing CVE-2023-25725. Ensure the virtual machine is properly configured with appropriate network security groups ('NetworkSecurityGroup') to restrict inbound traffic, only allowing necessary ports and protocols. Restrict public access to the virtual machine by implementing appropriate network segmentation and access controls. Update HAProxy to the latest version and implement robust input validation and sanitization within the application to prevent request smuggling. Prioritize patching and network security group configuration.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2023-25725 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2023-25725
