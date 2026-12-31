# Checks a list of known, malicious links when users click links in email. URLs are rewritten by default.
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_OUTLOOK_TENANT
FID: 160001400
FType: Checks a list of known, malicious links when users click links in email. URLs are rewritten by default. is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/checks-a-list-of-known-malicious-links-when-users-click-links-in-email-urls-are-rewritten-by

## Description

This setting specifies whether to enable Safe Links protection for email messages. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to 'Microsoft Defender'. From the left panel, under 'Email & collaboration', select 'Policies & rules'. On the 'Policies & rules' page , select 'Threat policies'. On the 'Threat policies' page, under 'Policies' section select 'Safe Links' option. Click on the policy name from the list of policies. On the policy panel, scroll till the end of the 'Protection settings' section and click on 'Edit protection settings'. On the 'URL & click protection settings' panel, under the 'Email' section, select suggested value for 'On: Safe Links checks a list of known, malicious links when users click links in email. URLs are rewritten by default.'. Click on 'Save'.
