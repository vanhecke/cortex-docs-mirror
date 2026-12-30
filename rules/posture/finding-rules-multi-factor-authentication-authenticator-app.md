# Multi-Factor Authentication/Authenticator App

ID: posture/finding-rules-multi-factor-authentication-authenticator-app
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Multi-Factor Authentication (MFA), or Two-Factor Authentication (2FA) requires a user to present more than one type of verification to authenticate to a system. MFA defends against the majority of password-related attacks, including brute-force, credential stuffing, and password spraying. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Navigate to APM. Select sensitive-data-scanner. Click on Organization settings and change it to Personal settings. Under the Security section click on Password & Authentication. Under Multi-Factor Authentication , click Add in Authenticator App. Scan the QR to setup.
