# Send all admin emails as BCC. This will hide the email addresses of recipients.
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000086
FType: Send all admin emails as BCC. This will hide the email addresses of recipients. is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/send-all-admin-emails-as-bcc-this-will-hide-the-email-addresses-of-recipients

## Description

Send all admin emails to be sent as BCC; this will hide the email addresses of recipients. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the Okta Admin Console using the Admin Account. Navigate to Settings > Account. In the Admin email notifications section, click on "Edit" and go to the Global notifications. Checkbox: Send all admin emails as BCC. This will hide the email addresses of the recipients. Click save.
