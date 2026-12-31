# Email Notifications on Password Change
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZENDESK_INSTANCE
FID: 160002253
FType: Email Notifications on Password Change is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/email-notifications-on-password-change

## Description

Sends email alerts to users when their password is changed to prevent unauthorized account access. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to your Zendesk instance as an admin. Open Admin Center → Account → Security → Advanced. Scroll to the Passwords section. Check the box labeled 'Send email notification when a password is changed'. Ensure this applies to agents, admins, and end users. Click Save to confirm the setting.
