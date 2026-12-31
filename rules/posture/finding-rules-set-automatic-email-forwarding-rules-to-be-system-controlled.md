# Set automatic email forwarding rules to be system controlled
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000448
FType: Automatic email forwarding rules to be system controlled is not set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/set-automatic-email-forwarding-rules-to-be-system-controlled

## Description

Set automatic email forwarding rules to be controlled by the system to prevent unauthorized forwarding. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Ensure that all users have an assigned outbound anti-spam policy with the ‘Automatic forwarding rules’ option set to recommended values which is “Automatic – System-controlled” or to “Off - Forwarding is disabled”, by either updating your existing policies or creating new ones.
