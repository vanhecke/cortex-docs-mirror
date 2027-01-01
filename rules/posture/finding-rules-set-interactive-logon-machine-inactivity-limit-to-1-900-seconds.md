# Set 'Interactive logon: Machine inactivity limit' to '1-900 seconds'
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000532
FType: Machine inactivity limit' to '1-900 seconds' is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/set-interactive-logon-machine-inactivity-limit-to-1-900-seconds

## Description

Set the Interactive logon: Machine inactivity limit to 1-900 seconds to log out inactive sessions. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
