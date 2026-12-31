# Enable session timeout for users for Zendesk
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160002930
FType: Session Timeout is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-session-timeout-for-users-for-zendesk

## Description

Configure session timeouts for users in Zendesk to log them out after inactivity, enhancing security. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To set an inactivity time-out period In Admin Center, click Account in the sidebar, then select Security > Advanced. On the Authentication tab, select a session expiration period for team members and end users under Session expiration. Maximum valid value is 2 hours for both. Click Save.
