# Accept channel email from these SMTP domains
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001518
FType: Accept channel email from these SMTP domains is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/accept-channel-email-from-these-smtp-domains

## Description

Used to limit the domain from which channels can receive emails. Recommended Value: Should not be equal to [ ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Teams" tab in the left panel by clicking on it. Click and navigate to "Teams settings". Scroll down to "Email integration" section and expand by clicking on it. Configure the domains in "Accept channel email from these SMTP domains" . Click on "Save".
