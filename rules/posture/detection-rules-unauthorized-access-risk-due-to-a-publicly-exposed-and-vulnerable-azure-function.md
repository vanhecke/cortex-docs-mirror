# Unauthorized access risk due to a publicly exposed and vulnerable Azure Function
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_APP_SERVICE
Clouds: AZURE
FID: 60001122
FType: Unauthorized access risk due to a publicly exposed and vulnerable Azure Function
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/unauthorized-access-risk-due-to-a-publicly-exposed-and-vulnerable-azure-function

## Description

Publicly accessible Azure Functions with critical or high vulnerabilities pose a significant security risk. Exploitation could lead to data breaches, service disruptions, and unauthorized access to sensitive resources. Attackers might leverage known vulnerabilities in publicly exposed Functions to gain unauthorized access. Successful exploitation could result in data exfiltration, application compromise, or denial-of-service attacks. This risk increases with the severity of the vulnerability. Mitigation involves restricting network access to the Azure Function App to authorized networks only. This limits potential attack vectors and reduces the likelihood of unauthorized access. Prioritize patching known vulnerabilities to eliminate exploitable weaknesses. Immediately review network security group rules and apply the principle of least privilege. Restrict access to only necessary IP addresses or virtual networks. Patch the identified vulnerabilities as soon as security updates are available.

## Remediation

[PUBLIC_ACCESS] Log in to the Azure portal Navigate to Function App Click on the reported Function App Under Settings section, Click on 'Networking' On the Networking page, under Inbound traffic configuration, select the Public network access setting. On the Access Restrictions page, review and remove the list of access restriction rules that are defined overly permissive for your app. To add an access restriction rule to your app, on the Access Restrictions page, select Add. The rule is only effective after saving. [VULNERABILITY] Investigate, assess, prioritize, and patch high or critical vulnerabilities 1: Investigate the affected software or package. Understand what the vulnerability is, what it affects, and how it can potentially be exploited. 2: Determine the exploitability of the vulnerability based on your system's configurations and environment. For instance, if the vulnerable software is not currently running or if the package is not in use, it may not be exploitable. 3: Prioritize the vulnerabilities that can be exploited remotely as they pose a higher risk. Once prioritized, apply patches or updates to fix the vulnerabilities. If patches are not immediately available, consider implementing temporary workarounds or mitigations to reduce the risk until a patch is released.
