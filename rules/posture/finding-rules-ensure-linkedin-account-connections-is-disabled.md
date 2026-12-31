# Ensure 'LinkedIn account connections' is disabled
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000282
FType: Ensure 'LinkedIn account connections' is disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-linkedin-account-connections-is-disabled

## Description

Disable 'LinkedIn account connections' to prevent users from connecting their personal LinkedIn accounts to your organization's systems or applications, thereby reducing the risk of data leakage or unauthorized access through social engineering. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To disable LinkedIn account connections: Navigate to Microsoft Entra ID admin center https://entra.microsoft.com/ Click to expand Microsoft Entra ID > Users select User settings. Under LinkedIn account connections select No. Click Save at the top of the page.
