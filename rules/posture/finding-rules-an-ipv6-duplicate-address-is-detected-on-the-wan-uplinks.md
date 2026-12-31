# An IPv6 duplicate address is detected on the WAN uplinks
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_MERAKI_ORGANIZATION
FID: 160000777
FType: An IPv6 duplicate address is detected on the WAN uplinks is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/an-ipv6-duplicate-address-is-detected-on-the-wan-uplinks

## Description

This alert will be triggered if the security appliance detects that two devices use the same IPv6 address on the WAN uplinks. IP conflicts generally result in connectivity issues for both devices. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the Meraki Dashboard. In the left-hand menu, click Network-wide. Under Network-wide, click Configure, Then select Alerts. Select a specific site on which the value need to be edited. Select suggested value for 'An IPv6 duplicate address is detected on the WAN uplinks' checkbox. Click on 'Save' button.
