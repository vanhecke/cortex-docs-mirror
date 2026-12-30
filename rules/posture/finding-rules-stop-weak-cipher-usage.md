# Stop weak cipher usage

ID: posture/finding-rules-stop-weak-cipher-usage
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Stop weak cipher usage, Enhances security by preventing the use of weak ciphers for encryption. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Review this security control list of exposed entities. Research why the identified clients and servers are using weak ciphers. Remediate the issues and disable use of RC4 and/or other weak ciphers (such as DES/3DES). To achieve a full score, you must remediate all exposed entities.
