# Replace the caller ID with
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001498
FType: Replace the caller ID with is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/replace-the-caller-id-with

## Description

Set the caller ID to be displayed for users as User's number, Anonymous, or Resource account. Recommended Value: Should be equal to [ LineUri ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Voice" tab in the left panel by clicking on it. Click and navigate to "Caller ID policies". Click on "Global (Org-wide default)" policy. From the dropdown "Replace the caller ID with" select User's number. Click on "Save".
