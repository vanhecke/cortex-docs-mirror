# Enable app request in self service for IOS
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JAMF_PRO_INSTANCE
FID: 160000024
FType: App request in self service for IOS is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-app-request-in-self-service-for-ios

## Description

Allow specified users to request APP Store apps directly from self service (IPad apps only) [SMTP and static user groups should be configured]. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Self service option and go to "App Request Form" tab. Choose the recommended value for the setting "Enable App Request in Self Service for IOS". [Disable]
