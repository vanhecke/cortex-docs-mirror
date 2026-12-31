# Surface hub accounts can send emails
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001527
FType: Surface hub accounts can send emails is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/surface-hub-accounts-can-send-emails

## Description

When On, Surface Hub accounts can send emails. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Teams" tab in the left panel by clicking on it. Click and navigate to "Teams settings". Scroll down to "Devices" section and expand by clicking on it. Toggle the "Surface Hub accounts can send emails" to recommended value. Click on "Save".
