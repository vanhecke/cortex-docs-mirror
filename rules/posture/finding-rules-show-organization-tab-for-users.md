# Show organization tab for users
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001526
FType: Show organization tab for users is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/show-organization-tab-for-users

## Description

When On, users see the Organization tab in their personal chat in Teams. The Organization tab shows the organizational hierarchy as defined in Microsoft Entra ID. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Teams" tab in the left panel by clicking on it. Click and navigate to "Teams settings". Scroll down to "Organization" section and expand by clicking on it. Toggle the "Show Organization tab for users" to recommended value. Click on "Save".
