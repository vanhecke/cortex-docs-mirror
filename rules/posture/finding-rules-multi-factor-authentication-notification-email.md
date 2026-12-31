# Multi-factor Authentication Notification email
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000805
FType: Multi-factor Authentication Notification email is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/multi-factor-authentication-notification-email

## Description

The default selection of Notify all admins sends an email to all Duo administrators at each user lockout. Notification emails get sent to administrators with "Active" status only. Use the Notify specific email address field to limit which Duo administrators receive lockout notifications or to specify a distribution list. Enable the Do not notify option to send no emails to administrators. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal. Click on Settings. Click on Lockout and Fraud, then move to Multi-Factor Authentication. Go to Notification Email. Select Notify all admins.
