# Enable Secure Downloads
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZENDESK_INSTANCE
FID: 160002265
FType: Secure Downloads is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-secure-downloads

## Description

Requires agents to enforce sign-in for attachments, preventing unauthorized access. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to Zendesk Admin Center. Go to Objects and rules → Tickets → Ticket settings. Scroll to the 'Attachments' section. Enable the checkbox for 'Enable secure downloads'. If messaging is used, also enable 'Enable secure downloads in messaging'. Click Save.
