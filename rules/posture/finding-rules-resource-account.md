# Resource account
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001609
FType: Resource account is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/resource-account

## Description

This setting controls the resource account that is used for shared calling. Recommended Value: Should be equal to [ ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Voice" tab in the left panel by clicking on it. Click and navigate to "Shared calling policies". Click on "Global (Org-wide default)" policy. Use the text box "Resource account" to input the recommended value. Click on "Save".
