# Hide Former Worker Personal Data when Rehired
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002227
FType: Hide Former Worker Personal Data when Rehired is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/hide-former-worker-personal-data-when-rehired

## Description

Hides the personal data of rehired former workers in their former worker records. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. With the search bar in the top right corner, search for "Edit Tenant Setup - HCM". Go to "Hide Former Worker Personal Data when Rehired" select the suitable option Click on "OK" button at the bottom
