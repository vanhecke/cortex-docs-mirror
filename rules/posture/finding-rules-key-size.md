# Key Size

ID: posture/finding-rules-key-size
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Key size used for certificates. Recommended Value: Should be equal to [ 4096 ]

## Response

Remediation Instructions: From the setup page on the lightning console expand the Security section of the navigation side bar. Click 'Certificate and Key Management' from the expanded section. From the list of certificates identify if any were created with key sizes below the suggested value. If a certificate has too small of a key size delete it and recreate with a conforming size.
