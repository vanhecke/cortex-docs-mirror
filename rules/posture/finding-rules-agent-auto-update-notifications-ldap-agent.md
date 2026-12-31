# Agent auto-update notifications: LDAP Agent
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000097
FType: LDAP Agent is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/agent-auto-update-notifications-ldap-agent

## Description

Superior org admins, read-only admins, mobile admins, and app admins receive automatic agent update email notifications by default. Potentially, dozens of email notifications could be sent daily. To reduce the number of notifications, these admins can unsubscribe from automatic agent update email notifications. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the Okta Admin Console with the admin account. Navigate to Settings > Account. In the "Admin Email Notifications" section, click on "Edit," then go to the "Global Notifications." Checkbox Agent Auto-Update Notifications: LDAP Agent. Click "Save".
