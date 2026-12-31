# Let Members Invite Others
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SENTRY_ORGANIZATION
FID: 160003059
FType: Let Members Invite Others is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/let-members-invite-others

## Description

Allow organization members to invite other members via email without needing org owner or manager approval. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Navigate to settings in the left panel. Select 'General settings' under the organization. Navigate 'Membership' under membership. Toggle 'Let Members Invite Others' button to the suggested value.
