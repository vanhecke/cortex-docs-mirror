# Certificate using SHA-1 signature

ID: posture/detection-rules-certificate-using-sha-1-signature
Severity: High
Type: Detection
MITRE: T1649 (T1649) (T1649)
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies certificates stored in Active Directory that use the deprecated SHA-1 hashing algorithm. SHA-1 is cryptographically broken and certificates using it can be forged.

## Response

Replace the SHA-1 certificate with one using SHA-256 or stronger. Re-enroll the certificate using a certificate template configured with SHA-256 signing algorithm. Update the CA configuration if it's still issuing SHA-1 certificates.
