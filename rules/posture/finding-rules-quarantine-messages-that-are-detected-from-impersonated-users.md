# Quarantine messages that are detected from impersonated users
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000470
FType: Quarantine messages that are detected from impersonated users is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/quarantine-messages-that-are-detected-from-impersonated-users

## Description

Quarantine messages detected from impersonated users to enhance email security. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Ensure that all users have an assigned anti-phishing policy with the ‘Enable users to protect’ option selected, and the ‘If message is detected as an impersonated user’ option set to ‘Quarantine the message’, by either updating your existing policies or creating new ones.
