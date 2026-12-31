# Remember devices for Windows Logon
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000820
FType: Remember devices for Windows Logon is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/remember-devices-for-windows-logon

## Description

Applies "remember me" settings for Duo-protected Windows login. Offers a balance between convenience and security. Can be set by group or user policy. Helps reduce repeated MFA prompts. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to Remembered Devices for Windows Logon. Do not enable the option to remember devices for Windows Logon.
