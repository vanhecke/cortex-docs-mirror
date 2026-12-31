# Passkeys (WebAuthn)
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000841
FType: Passkeys (WebAuthn) is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/passkeys-webauthn

## Description

Phishing-resistant passwordless authentication using public key cryptography; highly secure. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Navigate to Users > Administrators > Administrator Login Settings. Ensure Passkeys (WebAuthn) option is checked/enabled. Click Save.
