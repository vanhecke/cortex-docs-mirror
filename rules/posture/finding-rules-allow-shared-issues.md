# Allow Shared Issues
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SENTRY_ORGANIZATION
FID: 160003043
FType: Allow Shared Issues is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-shared-issues

## Description

This setting allows sharing of limited details on issues to anonymous users. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Navigate to settings in the left panel. Select 'Security & Privacy' under the organization. Navigate to 'Allow Shared Issues' under Security & Privacy. Toggle 'Allow Shared Issues' button to the suggested value. Click on Confirm.
