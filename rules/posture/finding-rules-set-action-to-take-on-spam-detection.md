# Set action to take on spam detection
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000469
FType: Action to take on spam detection is not set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/set-action-to-take-on-spam-detection

## Description

Define actions to take on spam detection to manage and mitigate spam. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Ensure that all users have an assigned inbound anti-spam policy with the ‘Spam message action’ option set to “Move message to Junk Email folder” or “Quarantine message”, by either updating your existing policies or creating new ones.
