# Device overages
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DROPBOX_TEAM
FID: 160000910
FType: Multiple accounts is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/device-overages

## Description

What should happen to a member who’s already over the limits?. Recommended Value: Should be one of these values: [ Remove all devices ], [ Remove oldest devices ]

## Remediation

Remediation Instructions: Log into the dropbox application. Click on 'Admin console' menu from left menu bar. Click on 'Settings' menu from left menu bar. Click on 'Device approvals' option under 'Devices' section. Select suggested value for 'Device overages' dropdown. Click on 'Save' button.
