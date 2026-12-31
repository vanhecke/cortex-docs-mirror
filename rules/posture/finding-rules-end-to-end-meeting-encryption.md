# End-to-end meeting encryption
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001461
FType: End-to-end meeting encryption is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/end-to-end-meeting-encryption

## Description

This setting determines whether end-to-end encrypted meetings are available for users. This setting requires a Teams Premium license. Read more about how to require end-to-end encryption for sensitive Teams meetings. Recommended Value: Should be equal to [ DisabledUserOverride ]

## Remediation

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Click on 'Enhanced encryption policies'. Click on 'Global (Org-wide default)' policy name. Select suggested value for 'End-to-end meeting encryption' dropdown. Click on 'Save' button.
