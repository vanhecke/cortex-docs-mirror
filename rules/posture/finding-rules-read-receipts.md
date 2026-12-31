# Read receipts
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001598
FType: Read receipts is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/read-receipts

## Description

When set as User controlled or Turned on for everyone, the sender of a chat message can be notified when their message is read by the recipient in 1:1 and group chats of 20 people or fewer. Recommended Value: Should be equal to [ None ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Messaging" tab in the left panel by clicking on it. Click and navigate to "Messaging policies". Click on "Global (Org-wide default)" policy. Use the dropdown "Read receipts" to select the recommended value. Click on "Save".
