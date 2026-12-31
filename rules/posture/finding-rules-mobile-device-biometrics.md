# Mobile device biometrics
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000840
FType: Mobile device biometrics is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/mobile-device-biometrics

## Description

Enables Face ID, Touch ID, or fingerprint unlock as part of MFA. Enhances convenience and security for mobile access. Recommended Value: Should be equal to [ Require additional biometric verification ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to the Mobile Device Biometrics section. Select Require additional biometric verification (recommended for security). Optionally, select Don't allow device passcode as a fallback when biometric verification fails to enforce stricter security. Click Save to apply the settings.
