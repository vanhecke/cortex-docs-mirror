# Require a secondary form of authentication to access meeting content
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001488
FType: Secondary form of authentication to access meeting content is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-a-secondary-form-of-authentication-to-access-meeting-content

## Description

Skype for Business users require a secondary form of authentication to access meeting content. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Teams' from left panel. Click on 'Team settings'. Select suggested option from 'Require a secondary form of authentication to access meeting content' dropdown menu. Click on 'Save' button.
