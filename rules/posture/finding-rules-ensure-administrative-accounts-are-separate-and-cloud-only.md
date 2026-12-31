# Ensure Administrative accounts are separate and cloud-only
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000278
FType: Administrative accounts are separate and cloud-only is not ensured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-administrative-accounts-are-separate-and-cloud-only

## Description

Admin accounts should be kept seperate from the typical userbase. This allows for tracking highly permissive user accounts. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Navigate to Microsoft 365 admin center Click to expand Users select Active users. Sort by the Licenses column. For each user account in an administrative role verify the following: The account is Cloud only (not synced) The account is assigned a license that is not associated with applications i.e. (Microsoft Entra ID P1, Microsoft Entra ID P2)
