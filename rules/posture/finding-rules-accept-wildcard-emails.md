# Accept Wildcard Emails
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZENDESK_INSTANCE
FID: 160002262
FType: Accept Wildcard Emails is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/accept-wildcard-emails

## Description

Allows ticket creation from any variation of the Zendesk support email. Increases risk of spam and impersonation. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log in to Zendesk Admin Center. Go to Channels → Email. Scroll to 'Accept wildcard emails'. Uncheck the box to disable. Click Save.
