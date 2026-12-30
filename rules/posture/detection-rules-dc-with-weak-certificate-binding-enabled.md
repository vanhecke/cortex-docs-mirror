# DC with weak certificate binding enabled

ID: posture/detection-rules-dc-with-weak-certificate-binding-enabled
Severity: High
Type: Detection
MITRE: T1649 (T1649) (T1649)
Tactics: TA0006 (TA0006) (TA0006), TA0004 (TA0004) (TA0004)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies Domain Controllers that do not enforce strong certificate binding. Without full enforcement (StrongCertificateBindingEnforcement = 2), the DC is vulnerable to certificate-based relay attacks.

## Response

Enable strong certificate binding enforcement on the Domain Controller by setting StrongCertificateBindingEnforcement to 2 (Full enforcement mode) in the registry at HKLM\SYSTEM\CurrentControlSet\Services\Kdc. This prevents certificate-based relay attacks.
