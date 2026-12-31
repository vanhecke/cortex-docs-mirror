# Allow users to generate access tokens
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ALTERYX_ORGANIZATION
FID: 160002483
FType: Allow users to generate access tokens is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-users-to-generate-access-tokens

## Description

Individual workspace users can generate their access tokens, which enable access to REST APIs when Allow Users To Generate Access Tokens is enabled. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Select the workspace. Click on the profile icon on the top right corner. Click on the 'Admin console' option. Click on the 'Workspace settings' from the extended left panel. Navigate to 'API'. Navigate to the 'Allow users to generate access tokens' section. Select the suggested value for the 'Allow users to generate access tokens' dropdown.
