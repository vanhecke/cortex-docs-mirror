# Maximum lifetime for user generated access tokens (days)
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ALTERYX_ORGANIZATION
FID: 160002484
FType: Maximum lifetime for user generated access tokens (days) is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/maximum-lifetime-for-user-generated-access-tokens-days

## Description

The maximum lifetime (in days) defines the maximum number of days a user-generated access token is authorized for use in the product. Recommended Value: Should be in range of [ 1 ] to [ 30 ]

## Remediation

Remediation Instructions: Log into the application. Select the workspace. Click on the profile icon on the top right corner. Click on the 'Admin console' option. Click on the 'Workspace settings' from the extended left panel. Navigate to 'API'. Navigate to the 'Maximum lifetime for user generated access tokens (days)' section. Select the suggested value for the 'Maximum lifetime for user generated access tokens (days)' dropdown.
