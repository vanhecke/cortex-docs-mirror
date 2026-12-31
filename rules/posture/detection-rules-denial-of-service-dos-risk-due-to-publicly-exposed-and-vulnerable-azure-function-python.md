# Denial of Service (DoS) risk due to publicly exposed and vulnerable Azure Function [Python, CVE-2021-20270]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_APP_SERVICE
Clouds: AZURE
FID: 60001211
FType: Denial of Service (DoS) risk due to publicly exposed and vulnerable Azure Function [Python, CVE-2021-20270]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/denial-of-service-dos-risk-due-to-publicly-exposed-and-vulnerable-azure-function-python

## Description

Publicly exposed Azure Functions written in Python and vulnerable to CVE-2021-20270 pose a significant Denial of Service (DoS) risk. Exploiting this vulnerability can render the function and potentially dependent services unavailable. Attackers can leverage this vulnerability by sending specially crafted requests to the publicly accessible Azure Function. Successful exploitation leads to resource exhaustion, causing a DoS condition and disrupting service availability. This impacts business operations and may cause reputational damage. Mitigation involves patching the vulnerable Azure Function to address CVE-2021-20270. Ensure the function's access restrictions are properly configured; restrict access to only authorized networks or users using 'Microsoft.Resources/subscriptions/resourceGroups/providers/Microsoft.Web/sites/functions/config' permission. This prevents unauthorized access and reduces the attack surface. Immediately patch the Python vulnerability and review access control settings for the Azure Function. Restrict network access using appropriate security groups and virtual networks. Regularly scan for vulnerabilities and update dependencies to proactively prevent future DoS risks.

## Remediation

[PUBLIC_ACCESS] Log in to the Azure portal Navigate to Function App Click on the reported Function App Under Settings section, Click on 'Networking' On the Networking page, under Inbound traffic configuration, select the Public network access setting. On the Access Restrictions page, review and remove the list of access restriction rules that are defined overly permissive for your app. To add an access restriction rule to your app, on the Access Restrictions page, select Add. The rule is only effective after saving. [VULNERABILITY] Identify and access the reported resource affected by CVE-2021-20270 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2021-20270
