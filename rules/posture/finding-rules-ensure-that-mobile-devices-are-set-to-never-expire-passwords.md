# Ensure that mobile devices are set to never expire passwords
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000334
FType: Mobile devices are set to never expire passwords is not ensured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-that-mobile-devices-are-set-to-never-expire-passwords

## Description

Configure mobile devices so that passwords do not expire, reducing the risk of password fatigue and frequent password changes. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To ensure that mobile devices are set to never expire passwords: Use the Microsoft Intune admin center Select Devices, then under Policy. select Configuration profiles Review the list of profiles. From there, go to the device policies page to remove any device security policies that expire passwords. Note: The default configuration is sufficient.
