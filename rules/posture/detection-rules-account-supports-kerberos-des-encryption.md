# Account supports Kerberos DES encryption

ID: posture/detection-rules-account-supports-kerberos-des-encryption
Severity: High
Type: Detection
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies accounts with weak DES Kerberos encryption enabled. DES is cryptographically weak and enables attackers to crack Kerberos traffic far more easily.

## Response

Disable DES encryption for this account. In Active Directory Users and Computers, open the account properties and uncheck 'Use Kerberos DES encryption types for this account'. Alternatively, update the msDS-SupportedEncryptionTypes attribute to remove DES cipher suites and ensure AES is enabled.
