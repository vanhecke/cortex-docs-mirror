# Mode for IP video
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001459
FType: Mode for IP video is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/mode-for-ip-video

## Description

This setting controls whether incoming and outgoing video can be turned on in meetings and group calls. Recommended Value: Should be equal to [ Disabled ]

## Remediation

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Meetings' from left panel. Click on 'Meeting Policies'. Click on 'Global (Org-wide default)' policy name. Navigate to 'Audio & video' section. Select suggested value for 'Mode for IP video' dropdown. Click on 'Save' button.
