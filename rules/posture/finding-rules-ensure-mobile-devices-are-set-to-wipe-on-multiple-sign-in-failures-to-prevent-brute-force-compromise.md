# Ensure mobile devices are set to wipe on multiple sign-in failures to prevent brute force compromise
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000337
FType: Mobile devices are set to wipe on multiple sign-in failures to prevent brute force compromise is not ensured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-mobile-devices-are-set-to-wipe-on-multiple-sign-in-failures-to-prevent-brute-force-compromise

## Description

Configure mobile devices to wipe data after multiple failed sign-in attempts to prevent brute force compromise. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To ensure mobile devices are set to wipe on multiple sign-in failures , use the Microsoft Intune admin center: Select Devices, then under Policy select Configuration profiles If there are no policies, select Create Policy. Set a Name for the policy, choose the appropriate Platform and select Device restrictions. In the Password section, ensure that Number of sign-in failures before wiping device is set to 10. In case there are existing policies - For each policy, Select by clicking on the name. In the Password section, ensure that Number of sign-in failures before wiping device is set to 10. Note: This option is not available for all types of devices.
