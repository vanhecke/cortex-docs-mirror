# Block suspicious password attempts from unknown devices
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000047
FType: Suspicious password attempts from unknown devices is not blocked
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/block-suspicious-password-attempts-from-unknown-devices

## Description

When this feature is enabled, your organization (org) blocks suspicious password attempts from unknown devices. Users who sign in to Okta with devices they've used before aren't locked out if another device, known to them personally or previously used by their account, causes a lockout. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In the Admin Console, go to Security > General. In the "Protect against password-based attacks" section, click "Edit". Select "Enabled" from the "Block suspicious password attempts from unknown devices" dropdown menu to enable this feature, or select "Disabled" to disable it. Click "Save".
