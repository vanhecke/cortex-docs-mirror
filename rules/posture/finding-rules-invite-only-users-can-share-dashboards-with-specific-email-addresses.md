# Invite-only Users can share dashboards with specific email addresses
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000243
FType: Invite-only Users can share dashboards with specific email addresses is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/invite-only-users-can-share-dashboards-with-specific-email-addresses

## Description

Users can share dashboards with specific email addresses. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Navigate to Organization settings. Click on Public Sharing. In the Settings Tab > Shared Dashboards > Enable. You will see a dropdown, toggle Invite-Only to enable.
