# Agents Can Change Requester
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZENDESK_INSTANCE
FID: 160002269
FType: Agents Can Change Requester is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/agents-can-change-requester

## Description

Controls if agents can change the ticket requester, prevents impersonation. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log in to Zendesk Admin Center. Go to Objects and rules → Tickets → Ticket settings. Scroll to the 'Agents can change requester' section. Uncheck the checkbox to disable agents from changing the requester. Click Save.
