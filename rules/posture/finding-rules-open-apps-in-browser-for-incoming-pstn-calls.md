# Open apps in browser for incoming PSTN calls
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001511
FType: Open apps in browser for incoming PSTN calls is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/open-apps-in-browser-for-incoming-pstn-calls

## Description

This setting controls whether apps are automatically opened in the browser for incoming PSTN calls to your users. This setting can be used to pass the phone of an inbound caller to an app to find the associated customer record while the call is taking place. Recommended Value: Should be equal to [ Disabled ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Voice" tab in the left panel by clicking on it. Click and navigate to "Calling policies". Click on "Global (Org-wide default)" policy. Toggle the "Open apps in browser for incoming PSTN calls" to recommended value. Click on "Save".
