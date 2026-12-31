# Voicemail for inbound calls
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001469
FType: Voicemail for inbound calls is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/voicemail-for-inbound-calls

## Description

When set to On or Let users decide, inbound calls can be sent to voicemail. Recommended Value: Should be equal to [ UserOverride ]

## Remediation

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Voice' from left panel. Click on 'Calling policies'. Click on 'Global (Org-wide default)' policy name. Select suggested option from 'Voicemail for inbound calls' dropdown menu. Click on 'Save' button.
