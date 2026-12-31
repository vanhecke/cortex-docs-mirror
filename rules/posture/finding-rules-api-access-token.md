# API Access Token
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ALTERYX_ORGANIZATION
FID: 160002482
FType: API Access Token is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/api-access-token

## Description

Users can optionally use a token for simpler use and enhanced security when accessing the REST APIs. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Select the workspace. Click on the profile icon on the top right corner. Click on the 'Admin console' option. Click on the 'Workspace settings' from the extended left panel. Navigate to 'API'. Navigate to the 'API Access Token' section. Select the suggested value for the 'API Access Token' dropdown.
