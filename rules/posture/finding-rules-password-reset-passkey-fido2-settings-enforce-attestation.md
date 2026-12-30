# Password reset - Passkey (FIDO2) settings - Enforce attestation

ID: posture/finding-rules-password-reset-passkey-fido2-settings-enforce-attestation
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Passkeys are a phishing-resistant, standards-based passwordless authentication method available from a variety of vendors. Learn more. Passkeys are not usable in the Self-Service Password Reset flow. Recommended Value: Should be equal to [ Fido2,true ]

## Response

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity panel from left panel. Navigate to Protection. Navigate to Password reset. Navigate to "Authentication methods". Click on "auth methods policy ". Click on "Passkey (FIDO2)". Click on "Configure" tab. Click on "Yes" against "Enforce attestation" under General. Click on "Save".
