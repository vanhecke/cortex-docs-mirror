# App Store Country Or Region
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JAMF_PRO_INSTANCE
FID: 160000025
FType: App Store Country Or Region is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/app-store-country-or-region

## Description

country-specific version of the Apple App Store that Jamf uses when locating and deploying apps to devices. Recommended Value: Should be equal to [ IN ]

## Remediation

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Self service option and go to "App Request Form" tab. Choose the recommended value for the setting "App Store Country Or Region". [depends on the region]
