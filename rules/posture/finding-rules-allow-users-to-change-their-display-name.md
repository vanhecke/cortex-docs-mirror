# Allow users to change their display name
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SLACK_ORGANIZATION
FID: 160001956
FType: Allow users to change their display name is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-users-to-change-their-display-name

## Description

Users will be able to change their display name to something other than the one from their Okta account. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Manage Organization' in the top right corner. Click on 'Security' from the left panel and click on the 'SSO settings' option. Navigate to 'Allow users to change their display name' and click on the 'Disable' button. Deselect the suggested value for 'Allow users to change their display name'.
