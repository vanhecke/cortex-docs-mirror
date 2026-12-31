# Immersive reader for messages (Guest)
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001541
FType: Immersive reader for messages (Guest) is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/immersive-reader-for-messages-guest

## Description

Allow guests to use Immersive Reader on messages. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Users" tab in the left panel by clicking on it. Click and navigate to "Guest access". Scroll down to "Messaging" section. Toggle the "Immersive reader for messages" switch to recommended value. Click on "Save".
