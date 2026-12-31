# Delete sent messages (Guest)
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001537
FType: Delete sent messages (Guest) is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/delete-sent-messages-guest

## Description

Allow guests to delete their chat messages. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Users" tab in the left panel by clicking on it. Click and navigate to "Guest access". Scroll down to "Messaging" section. Toggle the "Delete sent messages" switch to recommended value. Click on "Save".
