# Full-disk encryption
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000839
FType: Full-disk encryption is disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/full-disk-encryption

## Description

Ensures devices use disk encryption (like BitLocker or FileVault). Prevents data theft if the device is lost or stolen. Recommended Value: Should be equal to [ Block authentication from Android devices without full-disk encryption ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to the Full-Disk Encryption section. Select Block authentication from Android devices without full-disk encryption Click Save to apply the setting.
