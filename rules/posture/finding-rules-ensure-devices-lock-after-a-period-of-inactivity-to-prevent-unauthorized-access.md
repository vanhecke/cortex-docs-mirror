# Ensure devices lock after a period of inactivity to prevent unauthorized access
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000331
FType: Devices lock after a period of inactivity to prevent unauthorized access is not ensured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-devices-lock-after-a-period-of-inactivity-to-prevent-unauthorized-access

## Description

Configure devices to lock automatically after a period of inactivity, preventing unauthorized access. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To set mobile device management profiles, use the Microsoft Intune admin center: Select Devices, then under Policy select Configuration profiles If there are no policies, select Create Profile. Set a Name for the policy, choose the appropriate Platform and select Device restrictions. In the Password section, ensure that - For iOS/Mac devices - Maximum minutes after screen lock before password is required is set to Immediately. For all other types of devices Maximum minutes of inactivity until screen lock is set to 5 In case there are existing policies - Per each policy, in the Password section, ensure that - For iOS/Mac devices - Maximum minutes after screen lock before password is required is set to Immediately. For all other types of devices Maximum minutes of inactivity until screen lock is set to 5
