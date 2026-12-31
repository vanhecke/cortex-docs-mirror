# Operating systems Allow iOS devices
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000824
FType: Operating systems Allow iOS devices is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/operating-systems-allow-ios-devices

## Description

Permits access from iPhones and iPads. Common in BYOD environments. Can be combined with policies like screen lock and biometric enforcement. Recommended Value: Should be equal to [ If older than the latest version ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to the Operating Systems section. Select Allow iOS Devices to permit authentication from all iOS devices. Under Encourage users to update, choose Immediately to prompt users when their iOS version becomes out of date or reaches end-of-life. Under Block versions, select Immediately to block authentication from unsupported or outdated iOS versions.
