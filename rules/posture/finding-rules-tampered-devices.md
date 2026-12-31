# Tampered devices
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000837
FType: Tampered devices is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/tampered-devices

## Description

Identifies jailbroken or rooted phones. These devices are high risk and can be blocked or flagged. Critical for mobile security. Recommended Value: Should be equal to [ Block authentication from tampered devices ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to the Tampered Devices section. Select Block authentication from tampered devices. Click Save to apply the setting.
