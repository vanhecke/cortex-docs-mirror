# Giphy content rating (Guest)
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001539
FType: Giphy content rating (Guest) is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/giphy-content-rating-guest

## Description

Set Giphy GIF content allowed for guests. Allow all content, Moderate, or Strict. Recommended Value: Should be equal to [ Strict ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Users" tab in the left panel by clicking on it. Click and navigate to "Guest access". Scroll down to "Messaging" section. From the dropdown "Giphy content rating" select the recommended value. Click on "Save".
