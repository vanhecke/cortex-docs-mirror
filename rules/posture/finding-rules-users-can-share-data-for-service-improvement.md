# Users can share data for service improvement
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001478
FType: Users can share data for service improvement is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/users-can-share-data-for-service-improvement

## Description

If you turn on this setting, users can share voicemail and transcription data for training and improving accuracy. If you turn off this setting, voicemail data isn't shared. Recommended Value: Should be equal to [ Deny ]

## Remediation

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Voice' from left panel. Click on 'Voicemail policies'. Click on 'Global (Org-wide default)' policy name. Toggle the 'Users can share data for service improvement' to suggested value. Click on 'Save' button.
