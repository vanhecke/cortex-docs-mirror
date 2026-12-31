# Server Side Request Forgery (SSRF) risk due to publicly exposed and vulnerable Azure Virtual Machine [Node.js, CVE-2020-28168]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001205
FType: Server Side Request Forgery (SSRF) risk due to publicly exposed and vulnerable Azure Virtual Machine [Node.js, CVE-2020-28168]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/server-side-request-forgery-ssrf-risk-due-to-publicly-exposed-and-vulnerable-azure-virtual

## Description

Publicly exposed Azure Virtual Machines running vulnerable Node.js applications (CVE-2020-28168) risk Server-Side Request Forgery (SSRF) exploitation. An attacker could craft malicious requests, leveraging the vulnerability to access internal resources or perform actions on behalf of the server. This compromises data confidentiality and integrity, potentially leading to data exfiltration or unauthorized modifications. Attackers can exploit CVE-2020-28168 by sending crafted requests to the publicly accessible Node.js application. Successful exploitation grants the attacker the ability to make requests to internal systems, bypassing network security controls. This allows access to sensitive data, internal services, and potential pivoting to other systems within the network. Mitigation involves updating the Node.js application to a patched version addressing CVE-2020-28168. Restricting network access to the virtual machine to only authorized sources is also crucial. Implementing robust input validation and output encoding within the application further enhances security. Immediately update the Node.js application. Restrict public access to the virtual machine using network security groups or other access controls. Implement strong input validation and output encoding to prevent future vulnerabilities.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2020-28168 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2020-28168
