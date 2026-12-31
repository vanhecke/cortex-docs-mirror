# Enable impersonated user protection
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000471
FType: Impersonated user protection is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-impersonated-user-protection

## Description

Enable protection against impersonated users to mitigate impersonation threats. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Ensure that all users have an assigned anti-phishing policy with the ‘Enable users to protect’ option enabled and add email addresses with the Manage (x) sender(s) link, by either updating your existing policies or creating new ones.
