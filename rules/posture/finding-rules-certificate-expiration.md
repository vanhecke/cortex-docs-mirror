# Certificate Expiration

ID: posture/finding-rules-certificate-expiration
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Time until certificate expires. Recommended Value: At least [ 180 ]

## Response

Remediation Instructions: From the setup page on the lightning console expand the Security section of the navigation side bar. Click 'Certificate and Key Management' from the expanded section. If any certificate has less than 180 days until expiration, delete it and recreate if necessary.
