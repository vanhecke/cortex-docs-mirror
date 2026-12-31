# Set a honeytoken account
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000301
FType: Honeytoken account is not set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/set-a-honeytoken-account

## Description

Set up a honeytoken account, a decoy account with intentionally weak security, to detect and alert on unauthorized access attempts. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to the Honeytoken Settings page, Set at least one honeytoken account.
