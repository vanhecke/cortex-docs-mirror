# Collaborative annotations
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001560
FType: Collaborative annotations is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/collaborative-annotations

## Description

When On, participants can collaborate while sharing their screen during a Teams meeting. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Meeting policies". Click on "Global (Org-wide default)" policy. Scroll to "Content sharing" section and click to expand. Toggle the "Collaborative annotations" switch to recommended value. Click on "Save".
