# Stickers in conversations (Guest)
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001543
FType: Stickers in conversations (Guest) is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/stickers-in-conversations-guest

## Description

Allow guests to use Stickers. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Users" tab in the left panel by clicking on it. Click and navigate to "Guest access". Scroll down to "Messaging" section. Toggle the "Stickers in conversations" switch to recommended value. Click on "Save".
