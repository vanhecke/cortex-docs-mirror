# Remote code execution risk due to publicly exposed and vulnerable Azure function [Apache, CVE-2022-42889]
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_APP_SERVICE
Clouds: AZURE
FID: 60001231
FType: Remote code execution risk due to publicly exposed and vulnerable Azure function [Apache, CVE-2022-42889]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-vulnerable-azure-function-apache

## Description

Publicly accessible Azure Functions with the Apache vulnerability CVE-2022-42889 pose a significant remote code execution risk. Attackers can exploit this vulnerability to execute arbitrary code, potentially leading to data breaches or system compromise. Attackers might leverage publicly exposed endpoints to send malicious requests exploiting CVE-2022-42889. Successful exploitation grants them control, enabling data exfiltration, manipulation, or further lateral movement within the Azure environment. This compromises confidentiality, integrity, and availability. Mitigation involves promptly updating the Apache component within the vulnerable Azure Function to a patched version. This eliminates the exploitable vulnerability, preventing remote code execution attempts. Restricting network access to the function, using private endpoints or appropriate network security groups, further enhances security. Immediately update the Apache component to the latest version. Implement appropriate network access controls to restrict public access, ensuring only authorized entities can interact with the Azure Function. Regularly scan for and patch vulnerabilities to prevent future exposures.

## Remediation

[PUBLIC_ACCESS] Log in to the Azure portal Navigate to Function App Click on the reported Function App Under Settings section, Click on 'Networking' On the Networking page, under Inbound traffic configuration, select the Public network access setting. On the Access Restrictions page, review and remove the list of access restriction rules that are defined overly permissive for your app. To add an access restriction rule to your app, on the Access Restrictions page, select Add. The rule is only effective after saving. [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-42889 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-42889
