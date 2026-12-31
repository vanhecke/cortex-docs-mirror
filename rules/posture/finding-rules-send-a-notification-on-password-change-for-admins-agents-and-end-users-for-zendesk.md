# Send a notification on password change for admins, agents, and end users for Zendesk
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000434
FType: Send a notification on password change for admins, agents, and end users for Zendesk is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/send-a-notification-on-password-change-for-admins-agents-and-end-users-for-zendesk

## Description

Send notifications for password changes to admins, agents, and end users in Zendesk to enhance security awareness. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To send password-change notifications In Admin Center, click Account in the sidebar, then select Security > Advanced. On the Passwords tab, select Email notifications. Click Save.
