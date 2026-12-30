# DC with UPN certificate mapping enabled

ID: posture/detection-rules-dc-with-upn-certificate-mapping-enabled
Severity: High
Type: Detection
MITRE: T1649 (T1649) (T1649)
Tactics: TA0006 (TA0006) (TA0006), TA0004 (TA0004) (TA0004)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies Domain Controllers with UPN certificate mapping enabled. This allows authentication based solely on the UPN in a certificate, making the DC vulnerable to ESC14 attacks.

## Response

Disable UPN certificate mapping on the Domain Controller by removing bit 0x04 from the CertificateMappingMethods registry key at HKLM\SYSTEM\CurrentControlSet\Services\Kdc. Set the value to exclude UPN-only mapping to prevent ESC14 attacks.
