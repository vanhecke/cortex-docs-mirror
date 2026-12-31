# Disable link sharing in Drive
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002202
FType: Link sharing in Drive is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-link-sharing-in-drive

## Description

enabling this setting Disable link sharing in Drive. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. With the search bar in the top right corner, search for Edit tenant setup - system. Go to "Disable link sharing in Drive" select the suitable option Click on "OK" button at the bottom
