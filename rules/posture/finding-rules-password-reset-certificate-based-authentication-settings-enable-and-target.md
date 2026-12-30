# Password reset - Certificate-based authentication settings - Enable and Target

ID: posture/finding-rules-password-reset-certificate-based-authentication-settings-enable-and-target
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Certificate-based authentication is a passwordless, phising-resistant authentication method that uses x.509 certificates and an enterprise public key infrastructure (PKI) for authentication. Recommended Value: Should be equal to [ X509Certificate,enabled ]

## Response

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity panel from left panel. Navigate to Protection. Navigate to Password reset. Navigate to "Authentication methods". Click on "auth methods policy ". Click on "Certificate-based authentication". Toggle the "Enable" button under "Enable and Targets" to enable. Click on "Save".
