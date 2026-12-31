# Allow Copilot for B2B members
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001608
FType: Allow Copilot for B2B members is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-copilot-for-b2b-members

## Description

This setting allows external members from other organizations who have Copilot licenses to use Copilot when they join meetings hosted by your organization. Recommended Value: Should be equal to [ Disabled ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Users" tab in the left panel by clicking on it. Click on "B2B member access". Toggle the "Allow Copilot for B2B members" switch to recommended value. Click on "Save".
