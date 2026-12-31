# Deletion Schedules
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZENDESK_INSTANCE
FID: 160002252
FType: Deletion Schedules is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/deletion-schedules

## Description

Automates removal of users, tickets, and attachments based on lifecycle and compliance policies. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to your Zendesk instance as an admin. Open Admin Center → People → Configuration → Deletion Schedules. Enable automatic deletion for: End users flagged for removal, Closed tickets after X days, Unassociated attachments Set appropriate retention periods (e.g., 30-90 days) based on your data policy. Click Save to activate the deletion schedule.
