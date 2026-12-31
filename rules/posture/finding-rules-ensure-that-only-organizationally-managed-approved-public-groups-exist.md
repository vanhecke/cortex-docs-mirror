# Ensure that only organizationally managed/approved public groups exist
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000283
FType: Only organizationally managed/approved public groups exist is not ensured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-that-only-organizationally-managed-approved-public-groups-exist

## Description

Ensure that all existing public groups are officially managed and approved by your organization to maintain control over group memberships, access, and content sharing, reducing the risk of unauthorized information disclosure or misuse. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In the Microsoft 365 Administration portal, go to: Teams & groups -> Active teams & groups. For each group, under Settings, make sure Privacy is set to 'Private'.
