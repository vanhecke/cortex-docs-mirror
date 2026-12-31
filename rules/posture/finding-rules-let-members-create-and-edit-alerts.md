# Let Members Create and Edit Alerts
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SENTRY_ORGANIZATION
FID: 160003056
FType: Let Members Create and Edit Alerts is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/let-members-create-and-edit-alerts

## Description

This setting allows members to create, edit, and delete alert rules by granting the alerts:write scope. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Navigate to settings in the left panel. Select 'General settings' under the organization. Navigate 'Let Members Create and Edit Alerts' under membership. Toggle 'Let Members Create and Edit Alerts' button to the suggested value.
