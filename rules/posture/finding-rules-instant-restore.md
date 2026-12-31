# Instant Restore
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000812
FType: Instant Restore is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/instant-restore

## Description

Instant Restore enables account recovery of "Duo-Protected" accounts (accounts used to approve logins for Duo-protected applications and services) and "Duo Admin" administrator login accounts when a Duo Mobile user gets a new iOS or Android device. Recommended Value: Should be equal to [ Do not allow Instant Restore for Duo Mobile on Android and iOS ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on the Settings tab in the navigation menu. Select Duo Mobile App from the settings options. Navigate to the Instant Restore section. Select Do not allow Instant Restore for Duo Mobile on Android and iOS.
