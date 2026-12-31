# Business hours greeting
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001611
FType: Business hours greeting is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/business-hours-greeting

## Description

When this setting is turned On, authorized users can update the business hours greeting for an auto attendant. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Voice" tab in the left panel by clicking on it. Click and navigate to "Voice application policies". Click on "Global (Org-wide default)" policy. Scroll to "Auto attendants" section and click to expand. Use the toggle "Business hours greeting" to select the recommended value. Click on "Save".
