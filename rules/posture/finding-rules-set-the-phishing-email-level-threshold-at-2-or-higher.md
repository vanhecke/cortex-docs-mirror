# Set the phishing email level threshold at 2 or higher
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000459
FType: Phishing email level threshold at 2 or higher is not set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/set-the-phishing-email-level-threshold-at-2-or-higher

## Description

Move messages detected as impersonated users by mailbox intelligence to enhance security. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Ensure that all users have an assigned anti-phishing policy with the ‘Phishing email threshold’ option set to 2 or 3, by either updating your existing policies or creating new ones.
