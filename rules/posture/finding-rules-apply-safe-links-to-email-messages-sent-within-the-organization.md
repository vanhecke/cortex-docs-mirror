# Apply Safe Links to email messages sent within the organization
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_OUTLOOK_TENANT
FID: 160001401
FType: Apply Safe Links to email messages sent within the organization is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/apply-safe-links-to-email-messages-sent-within-the-organization

## Description

This setting specifies whether the Safe Links policy is applied to messages sent between internal senders and internal recipients within the same Exchange Online organization. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to 'Microsoft Defender'. From the left panel, under 'Email & collaboration', select 'Policies & rules'. On the 'Policies & rules' page , select 'Threat policies'. On the 'Threat policies' page, under 'Policies' section select 'Safe Links' option. Click on the policy name from the list of policies. On the policy panel, scroll till the end of the 'Protection settings' section and click on 'Edit protection settings'. On the 'URL & click protection settings' panel, under the 'Email' section, under the 'On: Safe Links checks a list of known, malicious links when users click links in email. URLs are rewritten by default.' section, select suggested value for 'Apply Safe Links to email messages sent within the organization'. Click on 'Save'.
