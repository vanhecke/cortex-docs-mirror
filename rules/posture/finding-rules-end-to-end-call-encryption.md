# End-to-end call encryption
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001460
FType: End-to-end call encryption is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/end-to-end-call-encryption

## Description

This setting determines whether end-to-end encrypted calling is available for users. Read more about how to configure end-to-end encryption for one-to-one Microsoft Teams calls. Recommended Value: Should be equal to [ DisabledUserOverride ]

## Remediation

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Click on 'Enhanced encryption policies'. Click on 'Global (Org-wide default)' policy name. Select suggested value for 'End-to-end call encryption' dropdown. Click on 'Save' button.
