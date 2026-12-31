# Privacy and security URL
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001551
FType: Privacy and security URL is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/privacy-and-security-url

## Description

The URL for your organization's legal site. Displayed in meeting invites. Recommended Value: Should not be equal to [ ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Meeting settings". Scroll down to "Email invitation" section and expand by clicking on it. Input the "Privacy and security URL" in the textbox. Click on "Save".
