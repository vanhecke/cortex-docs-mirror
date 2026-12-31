# Let Members Delete Events
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SENTRY_ORGANIZATION
FID: 160003055
FType: Let Members Delete Events is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/let-members-delete-events

## Description

This setting allows members to delete events (including the delete & discard action) by granting them the event:admin scope. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Navigate to settings in the left panel. Select 'General settings' under the organization. Navigate 'Let Members Delete Events' under membership. Toggle 'Let Members Delete Events' button to the suggested value.
