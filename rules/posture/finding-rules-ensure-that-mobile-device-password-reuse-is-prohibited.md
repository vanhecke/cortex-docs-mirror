# Ensure that mobile device password reuse is prohibited
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000336
FType: Mobile device password reuse is prohibited is not ensured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-that-mobile-device-password-reuse-is-prohibited

## Description

Prohibit the reuse of passwords on mobile devices to enhance security and prevent repeated breaches. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To set mobile device password reuse is prohibited, go to the Microsoft Intune admin center: Select Devices and then under Policy select Configuration profiles. If there are no configurations - select Create profile. Set a Name for the policy, choose the appropriate Platform and select Device restrictions. In the Password section, ensure that Prevent reuse of previous passwords is set to 5 or above. If there is existing configuration - Select the policy by clicking on its name. Click Edit next to Configuration settings. Under Password change Prevent reuse of previous passwords and set to 5 or above.
