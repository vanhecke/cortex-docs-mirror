# Password reset - Authentication method policies - Passkey (FIDO2) settings

ID: posture/finding-rules-password-reset-authentication-method-policies-passkey-fido2-settings
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Passkeys are a phishing-resistant, standards-based passwordless authentication method available from a variety of vendors. Learn more. Passkeys are not usable in the Self-Service Password Reset flow. Recommended Value: Should be equal to [ Fido2,enabled ]

## Response

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity panel from left panel. Navigate to Protection. Navigate to Password reset. Navigate to "Authentication methods". Click on "auth methods policy ". Click on "Passkey (FIDO2)". Toggle the "Enable" button under "Enable and Targets" to enable. Click on "Save".
