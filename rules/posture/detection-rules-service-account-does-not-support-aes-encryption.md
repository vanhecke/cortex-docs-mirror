# Service account does not support AES encryption

ID: posture/detection-rules-service-account-does-not-support-aes-encryption
Severity: Medium
Type: Detection
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies service accounts that are not configured to support AES encryption. These accounts likely fall back to weaker encryption protocols like RC4, which are vulnerable to Kerberoasting attacks.

## Response

Enable AES encryption for the service account. In Active Directory Users and Computers, open the account properties, go to the Account tab, and check 'This account supports Kerberos AES 128 bit encryption' and 'This account supports Kerberos AES 256 bit encryption'. Alternatively, update the msDS-SupportedEncryptionTypes attribute via PowerShell.
