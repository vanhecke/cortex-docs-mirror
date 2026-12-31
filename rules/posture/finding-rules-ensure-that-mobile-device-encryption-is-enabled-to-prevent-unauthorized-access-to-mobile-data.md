# Ensure that mobile device encryption is enabled to prevent unauthorized access to mobile data
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000330
FType: Mobile device encryption is enabled to prevent unauthorized access to mobile data is not ensured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-that-mobile-device-encryption-is-enabled-to-prevent-unauthorized-access-to-mobile-data

## Description

Enable encryption on mobile devices to protect sensitive data from unauthorized access. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To set mobile device management profiles, use the Microsoft Intune admin center: Select Devices, then under Policy select Configuration profiles If there are no policies, select Create Policy. Set a Name for the policy, choose the appropriate Platform and select Device restrictions. In the Password section, ensure that Encryption is set to Require. If the are existing policies, per each policy - Select the policy by clicking on it. Select Edit next to Configuration settings. In the Password section, ensure that Encryption is set to Require. Note: To comply, there should be at least one device configuration for Android with device password encryption.
