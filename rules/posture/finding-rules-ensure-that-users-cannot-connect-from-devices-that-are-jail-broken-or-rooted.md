# Ensure that users cannot connect from devices that are jail broken or rooted
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000326
FType: Users cannot connect from devices that are jail broken or rooted is not ensured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-that-users-cannot-connect-from-devices-that-are-jail-broken-or-rooted

## Description

Block connections from jailbroken or rooted devices to maintain the integrity and security of the network. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To ensure that users cannot connect from devices that are jail broken or rooted, use the Microsoft Intune admin center: Select Devices, then under Policy select Compliance Policies. If there are no policies, select Create Policy. Set a Name for the policy, choose the appropriate Platform. Under Settings and Device Health ensure that Jailbroken devices (for iOS devices) or Rooted devices (for Android devices) are set to Block. In case there are existing policies - Under Settings and Device Health ensure that Jailbroken devices (for iOS devices) or Rooted devices (for Android devices) are set to Block. To comply, all relevant mobile policies should be set this way.
