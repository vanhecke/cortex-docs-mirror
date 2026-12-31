# Set action to take on high confidence spam detection
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000456
FType: Action to take on high confidence spam detection is not set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/set-action-to-take-on-high-confidence-spam-detection

## Description

Set actions to take on high confidence spam detection to manage spam effectively. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Ensure that all users have an assigned inbound anti-spam policy with the ‘High confidence spam message action’ option set to “Quarantine message”, by either updating your existing policies or creating new ones.
