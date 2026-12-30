# Weak certificate encryption

ID: posture/detection-rules-weak-certificate-encryption
Severity: Medium
Type: Detection
MITRE: T1649 (T1649) (T1649)
Tactics: TA0006 (TA0006) (TA0006), TA0004 (TA0004) (TA0004)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies certificates stored in Active Directory with a key size smaller than 2048 bits or using the deprecated DSA encryption algorithm. Weak certificates can be exploited by attackers to impersonate users or systems that rely on certificate authentication.

## Response

Replace the certificate with one using a strong encryption algorithm (RSA or ECDSA) and a key size of at least 2048 bits for RSA or 256 bits for ECDSA. If the certificate uses DSA, reissue it with RSA or ECDSA. Remove the weak certificate from Active Directory after reissuing.
