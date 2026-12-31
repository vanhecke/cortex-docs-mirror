# Remote code execution (RCE) risk due to a publicly exposed Azure Function with Spring4Shell vulnerability
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_APP_SERVICE
Clouds: AZURE
FID: 60001119
FType: Remote code execution (RCE) risk due to a publicly exposed Azure Function with Spring4Shell vulnerability
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-rce-risk-due-to-a-publicly-exposed-azure-function-with-spring4shell

## Description

Publicly exposed Azure Functions with the Spring4Shell vulnerability (CVE-2022-22965 and CVE-2022-22963) pose a significant remote code execution (RCE) risk. Successful exploitation grants attackers complete control over the function and potentially the underlying infrastructure. Attackers can leverage the vulnerability by sending specially crafted HTTP requests to the exposed function. This allows them to execute arbitrary code, potentially leading to data breaches, system compromise, and service disruption. The public exposure significantly increases the attack surface and the likelihood of successful exploitation. Mitigation involves patching the Spring4Shell vulnerability by updating the function's dependencies to a secure version. Restricting network access to the function using appropriate firewall rules or virtual network configurations is crucial to reduce its attack surface. Regular security scanning and vulnerability management practices should also be implemented. Immediately patch the Spring4Shell vulnerability and restrict network access to the Azure Function. Implement robust security scanning and vulnerability management to prevent future exposures. Prioritize securing publicly accessible resources.

## Remediation

[PUBLIC_ACCESS] Log in to the Azure portal Navigate to Function App Click on the reported Function App Under Settings section, Click on 'Networking' On the Networking page, under Inbound traffic configuration, select the Public network access setting. On the Access Restrictions page, review and remove the list of access restriction rules that are defined overly permissive for your app. To add an access restriction rule to your app, on the Access Restrictions page, select Add. The rule is only effective after saving. [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-22963 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-22963 https://nvd.nist.gov/vuln/detail/CVE-2022-22965
