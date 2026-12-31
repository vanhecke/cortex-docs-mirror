# Private Ticket Groups (Enterprise only)
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZENDESK_INSTANCE
FID: 160002246
FType: Private Ticket Groups (Enterprise only) is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/private-ticket-groups-enterprise-only

## Description

Limits access to sensitive tickets based on group membership. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log in to your Zendesk instance as an admin. Open Admin Center → People → Team → Groups. Create a new group or edit an existing one to restrict access. Assign only authorized agents to groups handling sensitive tickets. Configure ticket routing rules to ensure private data stays within these groups. Review group assignments periodically.
