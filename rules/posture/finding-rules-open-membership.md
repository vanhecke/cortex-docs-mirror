# Open Membership
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SENTRY_ORGANIZATION
FID: 160003054
FType: Open Membership is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/open-membership

## Description

This setting allows organization members to freely join or leave any team. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Navigate to settings in the left panel. Select 'General settings' under the organization. Navigate 'Open Membership' under membership. Toggle 'Open Membership' button to the suggested value.
