# Add and use certified visuals only (block uncertified)
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003162
FType: Add and use certified visuals only (block uncertified) is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/add-and-use-certified-visuals-only-block-uncertified

## Description

Using this setting, users in the organization with permission to add and use visuals can only add and use certified visuals. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the gear icon of 'Setting'. Click on the 'Admin portal' option. Click on 'Tenant setting' from the left extended panel. Navigate to the 'Power BI visuals' section. Expand the 'Add and use certified visuals only (block uncertified)' section. Toggle the 'Add and use certified visuals only (block uncertified)' to suggested value. Click on the 'Apply' button.
