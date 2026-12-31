# Multi-Factor Authentication/Authenticator App
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000227
FType: Multi-Factor Authentication/Authenticator App is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/multi-factor-authentication-authenticator-app

## Description

Multi-Factor Authentication (MFA), or Two-Factor Authentication (2FA) requires a user to present more than one type of verification to authenticate to a system. MFA defends against the majority of password-related attacks, including brute-force, credential stuffing, and password spraying. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Navigate to APM. Select sensitive-data-scanner. Click on Organization settings and change it to Personal settings. Under the Security section click on Password & Authentication. Under Multi-Factor Authentication , click Add in Authenticator App. Scan the QR to setup.
