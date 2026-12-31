# Ensure mobile devices require the use of a password
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000335
FType: Mobile devices require the use of a password is not ensured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-mobile-devices-require-the-use-of-a-password

## Description

Mandate the use of passwords on all mobile devices to secure access. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To set mobile device management profiles, use the Microsoft Intune admin center: Select Devices, then under Policy select Configuration profiles If there are no policies, select Create Policy. Set a Name for the policy, choose the appropriate Platform and under Profile type select Device restrictions. Click on the new policy name. Under Configuration settings click Edit. In the Password section, ensure that Password is set to Require. If there are existing policies, per each policy - Select the policy by clicking on it. Select Edit next to Configuration settings. In the Password section, ensure that Password is set to Require.
