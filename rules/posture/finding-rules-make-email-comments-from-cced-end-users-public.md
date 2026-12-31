# Make Email Comments from CCed End Users Public
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZENDESK_INSTANCE
FID: 160002266
FType: Make Email Comments from CCed End Users Public is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/make-email-comments-from-cced-end-users-public

## Description

Controls if CCed users email replies are publicly visible, reducing unauthorized data exposure. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log in to Zendesk Admin Center. Go to Objects and rules → Tickets → Ticket settings. Scroll to the 'Attachments' section. Locate the setting 'Make email comments from CCed end users public'. Uncheck this option to prevent public visibility. Click Save.
