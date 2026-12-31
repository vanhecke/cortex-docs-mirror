# Anybody Can Submit Tickets
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZENDESK_INSTANCE
FID: 160002255
FType: Anybody Can Submit Tickets is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/anybody-can-submit-tickets

## Description

Controls if external users can submit support tickets or only authenticated users. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log in as admin. Open Admin Center → People → Configuration → Settings. Locate 'Anybody can submit tickets'. Disable to restrict submission to authenticated users. Save changes.
