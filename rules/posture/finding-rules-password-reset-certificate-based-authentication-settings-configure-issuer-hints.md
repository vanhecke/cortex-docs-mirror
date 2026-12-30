# Password reset - Certificate-based authentication settings - Configure - Issuer Hints

ID: posture/finding-rules-password-reset-certificate-based-authentication-settings-configure-issuer-hints
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Enable issuer hints to show only the valid certificates in the certificate picker during authentication. Recommended Value: Should be equal to [ X509Certificate,enabled ]

## Response

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity panel from left panel. Navigate to Protection. Navigate to Password reset. Navigate to "Authentication methods". Click on "auth methods policy ". Click on "Certificate-based authentication". Click on "Configure" tab. Check "Issuer Hints" checkbox. Click on "Save".
