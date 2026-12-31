# Ensure mobile device management policies are set to require advanced security configurations
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000327
FType: Mobile device management policies are set to require advanced security configurations is not ensured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-mobile-device-management-policies-are-set-to-require-advanced-security-configurations

## Description

Enforce mobile device management (MDM) policies that mandate advanced security settings to protect organizational data on mobile devices. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To set mobile device management profiles, use the Microsoft Intune admin center: Select Devices and then under Policy select Configuration profiles Select Create profile to create a new profile. Select the appropriate Platform (iOS or Android). Choose, based on your organization's needs, the desired settings from the configuration screens. Note that the condition to comply is the mere existence of such profile, the specific settings should be decided according to your organization's needs. To comply, there should be at least one configuration policy for mobile devices. It is suggested to create two policies for both iOS and Android.
