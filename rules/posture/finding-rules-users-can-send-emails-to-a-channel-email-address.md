# Users can send emails to a channel email address
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001486
FType: Users can send emails to a channel email address is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/users-can-send-emails-to-a-channel-email-address

## Description

When On, users can send emails to a channel email address and the email appears in the channel. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Teams' from left panel. Click on 'Team settings'. Toggle the 'Users can send emails to a channel email address' to suggested value. Click on 'Save' button.
