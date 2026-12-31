# External location lookup mode
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001528
FType: External location lookup mode is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/external-location-lookup-mode

## Description

Turn on this setting to allow your end users to configure their emergency address when they're working from a network location outside of the corporate network. Read more about emergency addresses for remote locations and how to add, change, or remove an emergency location or place for an emergency location for your organization. Recommended Value: Should be equal to [ Disabled ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Voice" tab in the left panel by clicking on it. Click and navigate to "Emergency policies" and then click on "Calling policies" tab in right panel. Click on "Global (Org-wide default)" policy. Toggle the "External location lookup mode" to recommended value. Click on "Save".
