# Identity does not support AES encryption

ID: posture/finding-rules-identity-does-not-support-aes-encryption
Severity: Informational
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies accounts that are not configured to support AES encryption. These accounts likely fall back to weaker encryption protocols like RC4, which are vulnerable to Kerberoasting attacks.
