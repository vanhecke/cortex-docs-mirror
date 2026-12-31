# Enable Intelligence for impersonation protection
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_OUTLOOK_TENANT
FID: 160001393
FType: Intelligence for impersonation protection is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-intelligence-for-impersonation-protection

## Description

Impersonation protection looks for domains that are similar. For example, if your domain is contoso.com, we check for different top-level domains (.com, .biz, etc.), but also domains that are even somewhat similar. For example, contosososo.com or contoabcdef.com might be seen as impersonation attempts of contoso.com. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to 'Microsoft Defender'. From the left panel, under 'Email & collaboration', select 'Policies & rules'. On the 'Policies & rules' page , select 'Threat policies'. On the 'Threat policies' page, under 'Policies' section select 'Anti-phishing' option. Click on the policy name from the list of policies. On the policy panel, scroll till the end of the 'Phishing threshold & protection' section and click on 'Edit protection settings'. On the 'Edit protection settings' panel, under the 'Add trusted senders and domains' select suggested value for 'Enable Intelligence for impersonation protection'. Click on 'Save'.
