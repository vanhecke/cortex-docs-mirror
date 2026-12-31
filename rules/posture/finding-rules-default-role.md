# Default Role
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SENTRY_ORGANIZATION
FID: 160003053
FType: Default Role is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/default-role

## Description

This setting allows new member to receive a default role in the organization. Recommended Value: Should be one of these values: [ member ], [ billing ]

## Remediation

Remediation Instructions: Log into the application. Navigate to settings in the left panel. Select 'General settings' under the organization. Select the suggested value from the 'Default Role' dropdown under membership.
