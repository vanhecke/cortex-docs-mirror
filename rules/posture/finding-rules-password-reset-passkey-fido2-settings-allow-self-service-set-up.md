# Password reset - Passkey (FIDO2) settings - Allow self-service set up

ID: posture/finding-rules-password-reset-passkey-fido2-settings-allow-self-service-set-up
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Passkeys are a phishing-resistant, standards-based passwordless authentication method available from a variety of vendors. Passkeys are not usable in the Self-Service Password Reset flow. Recommended Value: Should be equal to [ Fido2,true ]

## Response

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity panel from left panel. Navigate to Protection. Navigate to Password reset. Navigate to "Authentication methods". Click on "auth methods policy ". Click on "Passkey (FIDO2)". Click on "Configure" tab. Click on "Yes" against "Allow self-service set up" under General. Click on "Save".
