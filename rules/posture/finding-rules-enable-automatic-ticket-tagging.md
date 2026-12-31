# Enable Automatic Ticket Tagging
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZENDESK_INSTANCE
FID: 160002268
FType: Automatic Ticket Tagging is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-automatic-ticket-tagging

## Description

Auto-tags based on content; can surface sensitive info automatically. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log in to Zendesk Admin Center. Go to Objects and rules → Tickets → Ticket settings. Scroll to the 'Tags' section. Locate the setting 'Enable automatic ticket tagging'. Optionally disable this setting to avoid unintentional exposure of sensitive content. Click Save.
