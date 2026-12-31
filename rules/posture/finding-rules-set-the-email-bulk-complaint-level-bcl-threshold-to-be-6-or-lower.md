# Set the email bulk complaint level (BCL) threshold to be 6 or lower
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000451
FType: Email bulk complaint level (BCL) threshold to be 6 or lower is not set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/set-the-email-bulk-complaint-level-bcl-threshold-to-be-6-or-lower

## Description

Set the email bulk complaint level (BCL) threshold to 6 or lower to manage email reputation. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Ensure that all users have an assigned inbound anti-spam policy with the ‘Bulk email spam action’ option enabled and the ‘Bulk email threshold’ option set to 6 or lower, by either updating your existing policies or creating new ones.
