# Translate messages
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001604
FType: Translate messages is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/translate-messages

## Description

Turn on this setting to let users automatically translate Teams messages into the language specified by their personal language settings for Microsoft 365 or Office 365. Read more on inline message translation in Microsoft Teams. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Messaging" tab in the left panel by clicking on it. Click and navigate to "Messaging policies". Click on "Global (Org-wide default)" policy. Toggle the switch "Translate messages" to select the recommended value. Click on "Save".
