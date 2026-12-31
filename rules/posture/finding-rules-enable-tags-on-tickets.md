# Enable Tags on Tickets
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZENDESK_INSTANCE
FID: 160002267
FType: Tags on Tickets is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-tags-on-tickets

## Description

Allows tagging of tickets; disable if tagging could reveal sensitive metadata. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log in to Zendesk Admin Center. Go to Objects and rules → Tickets → Ticket settings. Scroll to the 'Tags' section. Locate the setting 'Enable tags on tickets'. Optionally disable this if tags may expose sensitive internal information. Click Save.
