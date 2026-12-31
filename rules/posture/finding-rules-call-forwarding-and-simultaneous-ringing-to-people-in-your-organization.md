# Call forwarding and simultaneous ringing to people in your organization
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001508
FType: Call forwarding and simultaneous ringing to people in your organization is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/call-forwarding-and-simultaneous-ringing-to-people-in-your-organization

## Description

Controls whether incoming calls can be forwarded to other users or can ring another person in your organization at the same time. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Voice" tab in the left panel by clicking on it. Click and navigate to "Calling policies". Click on "Global (Org-wide default)" policy. Toggle the "Call forwarding and simultaneous ringing to people in your organization" to recommended value. Click on "Save".
