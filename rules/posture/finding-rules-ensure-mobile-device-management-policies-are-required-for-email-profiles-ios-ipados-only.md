# Ensure mobile device management policies are required for email profiles - iOS/iPadOS only
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000332
FType: Mobile device management policies are required for email profiles - iOS/iPadOS only is not ensured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-mobile-device-management-policies-are-required-for-email-profiles-ios-ipados-only

## Description

Require MDM policies for email profiles on iOS/iPadOS devices to ensure secure email access. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To set mobile device management profiles, use the Microsoft Intune admin center: Select Devices, then under Policy select Compliance policies For all the policies that are applied to "iOS/iPadOS" complete the following Select the policy by clicking on its name. Under Manage select Properties Select Edit next to Compliance settings Under Email ensure that Unable to set up email on the device is set to Require.
