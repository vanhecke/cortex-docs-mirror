# Max Session Duration
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000249
FType: Max Session Duration is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/max-session-duration

## Description

Affects how long users of your organization can stay logged in. Changing session duration will not impact current sessions. Recommended Value: At most [ 900 ]

## Remediation

Remediation Instructions: Navigate to Organization settings. Go to General > Preferences. Go to Max Session Duration > Edit. Set value in hours . Save.
