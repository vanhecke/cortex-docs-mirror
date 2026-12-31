# Server Side Request Forgery (SSRF) risk due to publicly exposed and vulnerable Azure Function [Node.js, CVE-2020-28168]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_APP_SERVICE
Clouds: AZURE
FID: 60001209
FType: Server Side Request Forgery (SSRF) risk due to publicly exposed and vulnerable Azure Function [Node.js, CVE-2020-28168]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/server-side-request-forgery-ssrf-risk-due-to-publicly-exposed-and-vulnerable-azure-function

## Description

Publicly exposed Azure Functions utilizing Node.js and vulnerable to CVE-2020-28168 present a significant Server-Side Request Forgery (SSRF) risk. Attackers can exploit this vulnerability to make unauthorized requests on behalf of the server, potentially accessing internal systems or sensitive data. An attacker could craft malicious requests targeting internal APIs or services accessible only from within the Azure network. This allows exfiltration of sensitive data or manipulation of internal systems, leading to data breaches, service disruptions, or even complete compromise. Successful exploitation compromises confidentiality and integrity. Mitigate this risk by immediately patching the affected Azure Functions to address CVE-2020-28168. Ensure that the updated Node.js version includes the necessary security fixes. Restrict network access to the Azure Function, limiting exposure to only necessary IPs or services using appropriate network security groups. To prevent future occurrences, implement robust input validation and sanitization for all user-provided data processed by the Azure Function. Regularly update all dependencies and scan for vulnerabilities. Restrict 'Microsoft.Web/sites/config' permission to only authorized users and regularly review network configurations.

## Remediation

[PUBLIC_ACCESS] Log in to the Azure portal Navigate to Function App Click on the reported Function App Under Settings section, Click on 'Networking' On the Networking page, under Inbound traffic configuration, select the Public network access setting. On the Access Restrictions page, review and remove the list of access restriction rules that are defined overly permissive for your app. To add an access restriction rule to your app, on the Access Restrictions page, select Add. The rule is only effective after saving. [VULNERABILITY] Identify and access the reported resource affected by CVE-2020-28168 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2020-28168
