# Password reset - Certificate-based authentication settings - Configure - Certificate revocation list (CRL) validation

ID: posture/finding-rules-password-reset-certificate-based-authentication-settings-configure-certificate-revocation
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting requires a CRL check for every certificate authority (CA). If the CRL distribution point is empty or not configured for your CAs, the authentication will fail. You can exempt certificate authorities from the CRL validation requirement. Recommended Value: Should be equal to [ X509Certificate,enabled ]

## Response

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity panel from left panel. Navigate to Protection. Navigate to Password reset. Navigate to "Authentication methods". Click on "auth methods policy ". Click on "Certificate-based authentication". Click on "Configure" tab. Check "Require CRL validation (recommended)" checkbox. Click on "Save".
