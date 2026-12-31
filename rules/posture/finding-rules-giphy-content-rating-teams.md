# Giphy content rating (Teams)
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001624
FType: Giphy content rating (Teams) is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/giphy-content-rating-teams

## Description

This setting is used to set the Giphy content rating. Recommended Value: Should be equal to [ Strict ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Teams" tab in the left panel by clicking on it. Click and navigate to "Manage teams". Click on the team from the list to change its configuration. Click on "Edit" button beside "Fun settings". Use the dropdown "Giphy content rating" to select the recommended value. Click on "Apply".
