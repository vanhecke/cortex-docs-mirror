# Enable the user impersonation safety tip
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000467
FType: User impersonation safety tip is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-the-user-impersonation-safety-tip

## Description

Enable the user impersonation safety tip to inform users of possible impersonation attempts. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Ensure that all users have an assigned anti-phishing policy with the ‘Enable users to protect’ and ‘Show user impersonation safety tip’ options enabled, by either updating your existing policies or creating new ones.
