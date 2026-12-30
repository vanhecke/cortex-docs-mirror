# Unexpected user in Cert Publishers group

ID: posture/detection-rules-unexpected-user-in-cert-publishers-group
Severity: High
Type: Detection
MITRE: T1649 (T1649) (T1649), T1098 (T1098) (T1098)
Tactics: TA0004 (TA0004) (TA0004), TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies unexpected user accounts in the Cert Publishers group. Unauthorized members can introduce a potentially harmful Certificate Authority that will be trusted by all domain clients, and combined with write access to NTAuthCertificates, can forge certificates for client authentication against any user in the domain.

## Response

Review the membership of the Cert Publishers group and remove any unauthorized user accounts. Only Certificate Authority (CA) computer accounts should be members of this group. Remove any user accounts or service accounts. Regularly audit this group as part of your privileged access management process to prevent unauthorized certificate issuance.
