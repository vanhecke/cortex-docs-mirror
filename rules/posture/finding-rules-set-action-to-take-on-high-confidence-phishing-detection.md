# Set action to take on high confidence phishing detection
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000455
FType: Action to take on high confidence phishing detection is not set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/set-action-to-take-on-high-confidence-phishing-detection

## Description

Define actions to take on high confidence phishing detection to mitigate phishing risks. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Ensure that all users have an assigned inbound anti-spam policy with the ‘High confidence phishing message action’ option set to “Quarantine message”, by either updating your existing policies or creating new ones.
